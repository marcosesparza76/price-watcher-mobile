PriceWatcher Mobile — Local-First Price & Outlier Monitoring App
A cross-platform mobile application built in Python that monitors prices of user-defined products, articles, or services across selected platforms, detects statistical price outliers (discounts, flash sales, pricing errors), and sends local alerts—operating entirely on the user's device with zero cloud infrastructure costs.
1. Project Overview & Architecture
Core Concept
Users configure specific items to track, target platforms (default or custom), monitoring duration, and polling frequency. The app executes scheduled background checks directly from the mobile device, stores historical pricing locally, and triggers push notifications when an outlier or target discount threshold is detected.
Architectural Principles
 * Local-First / Zero-Server Architecture: All scraping, statistical analysis, scheduling, and storage run on the client device using its own network connectivity and local storage, eliminating backend hosting and bandwidth expenses.
 * Deferred & Resource-Aware Execution: Background tasks are scheduled via OS-level task managers (e.g., Android WorkManager / iOS Background Tasks) with constraints (Wi-Fi only, charging state, or user-defined intervals) to minimize battery drain and mobile data consumption.
 * Adaptive Extraction Engine: Modular parser architecture combining lightweight HTTP requests/HTML parsing with rule-based or LLM-assisted schema adaptation to handle varying e-commerce page structures without rigid per-site scrapers.
 * Privacy by Design: User search queries, tracking preferences, and price histories remain exclusively on the device.
2. Technology Stack
| Layer | Technology | Purpose |
|---|---|---|
| Core Language | Python 3.11+ | Application logic, scraping, statistical analysis, and orchestration |
| Mobile UI & Packaging | Kivy (with Buildozer) or BeeWare (Briefcase) | Cross-platform native compilation for Android (.apk/.aab) and iOS |
| Local Database | SQLite3 | Lightweight relational storage for items, schedules, price history, and alerts |
| HTTP & Parsing | httpx / requests, BeautifulSoup4, selectolax | Asynchronous/lightweight page fetching and fast DOM parsing |
| Outlier Detection | statistics / numpy (lightweight) | Rolling mean, standard deviation (Z-score), IQR, and percentage-drop evaluation |
| Background Scheduling | plyer / pyjnius (WorkManager on Android) | OS-compliant periodic task execution and native local push notifications |
3. Data Flow & Execution Pipeline
[User Configuration]
  │  (Item query, platforms, duration, frequency, discount threshold)
  ▼
[SQLite: tracked_items & schedules]
  │
  ▼
[OS Background Scheduler (WorkManager / BackgroundTasks)]
  │  (Triggers per item frequency; respects battery/network constraints)
  ▼
[Adaptive Scraper Engine]
  │  (Fetches target URLs -> Extracts price, currency, stock, metadata)
  ▼
[Data Normalization & Validation]
  │  (Sanitizes currency/formatting, filters out-of-stock or invalid listings)
  ▼
[SQLite: price_history] ──► [Outlier & Anomaly Detector]
                              │  (Evaluates % drop vs. historical median/mean, IQR, or Z-score)
                              ▼
                     [Outlier Detected?]
                       ├── No  ──► Sleep until next scheduled interval
                       └── Yes ──► [SQLite: alerts_log] ──► [Local Push Notification]

Step-by-Step Workflow
 * Item Registration: User defines search terms/URLs, selects platforms, sets monitoring window (e.g., 30 days) and polling interval (e.g., every 6 hours, daily, weekly), and specifies alert criteria (e.g., \ge 30\% below historical median).
 * Scheduled Polling: The task dispatcher queries SQLite for items due for a check and executes lightweight HTTP requests with randomized User-Agents and rate limiting.
 * Extraction & Persistence: Extracted prices are normalized and appended to price_history with timestamps.
 * Statistical Evaluation: The detector compares the newly fetched price against the item's rolling baseline (median, IQR, or Z-score).
 * Notification & Error Handling: Valid anomalies generate a local notification with a direct link to the offer. Network timeouts, CAPTCHAs, or DOM layout shifts are logged in error_logs with exponential backoff retries.
4. Recommended Repository Structure
price-watcher-mobile/
├── README.md
├── requirements.txt
├── buildozer.spec                  # Build configuration for Android/iOS (if using Kivy)
├── pyproject.toml                  # Project & packaging metadata (if using BeeWare)
├── .gitignore
├── src/
│   ├── main.py                     # Application entry point & UI lifecycle initialization
│   ├── config/
│   │   ├── __init__.py
│   │   ├── settings.py             # App constants, default platforms, user-agent pools
│   │   └── platforms.json          # Default platform selectors and search URL templates
│   ├── database/
│   │   ├── __init__.py
│   │   ├── db_manager.py           # SQLite connection pool, migrations, CRUD operations
│   │   └── schema.sql              # Table definitions (items, price_history, alerts, logs)
│   ├── scraper/
│   │   ├── __init__.py
│   │   ├── fetcher.py              # Async HTTP client, retry logic, rate limiting
│   │   ├── parser.py               # Generic & platform-specific HTML/JSON price extractors
│   │   └── adaptive_extractor.py   # Heuristic/AI-assisted selector adaptation for dynamic sites
│   ├── analytics/
│   │   ├── __init__.py
│   │   ├── normalizer.py           # Currency cleaning, unit normalization, duplicate filtering
│   │   └── outlier_detector.py     # Percentage drop, IQR, and Z-score anomaly detection
│   ├── scheduler/
│   │   ├── __init__.py
│   │   ├── task_runner.py          # Orchestrates due checks and updates next_run timestamps
│   │   └── native_bridge.py        # Android WorkManager / iOS background task bindings
│   ├── notifications/
│   │   ├── __init__.py
│   │   └── alert_manager.py        # Local push notifications and alert deduplication
│   └── ui/
│       ├── __init__.py
│       ├── screens/                # Home dashboard, Add Item, Price History Chart, Settings
│       └── widgets/                # Reusable UI cards, frequency selectors, alert badges
├── tests/
│   ├── test_parser.py
│   ├── test_outlier_detector.py
│   └── test_db_manager.py
└── docs/
    ├── architecture.md
    └── methodology.md              # Agile sprint backlog & ITIL incident/change notes

5. Database Schema (SQLite)
CREATE TABLE IF NOT EXISTS tracked_items (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    query_or_url TEXT NOT NULL,
    platform TEXT NOT NULL,
    frequency_minutes INTEGER NOT NULL DEFAULT 1440,
    discount_threshold_pct REAL NOT NULL DEFAULT 25.0,
    expires_at DATETIME,
    last_checked_at DATETIME,
    is_active INTEGER NOT NULL DEFAULT 1,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS price_history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    item_id INTEGER NOT NULL,
    price REAL NOT NULL,
    currency TEXT NOT NULL DEFAULT 'ARS',
    source_url TEXT,
    recorded_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (item_id) REFERENCES tracked_items(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS alerts_log (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    item_id INTEGER NOT NULL,
    detected_price REAL NOT NULL,
    baseline_price REAL NOT NULL,
    discount_pct REAL NOT NULL,
    notified_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (item_id) REFERENCES tracked_items(id) ON DELETE CASCADE
);

6. Installation & Local Development Setup
Prerequisites
 * Python 3.11 or higher
 * Git
 * For Android builds (Linux/WSL2/macOS): Buildozer, Android SDK/NDK, Java JDK 17
1. Clone the Repository
git clone https://github.com/<your-username>/price-watcher-mobile.git
cd price-watcher-mobile

2. Create Virtual Environment & Install Dependencies
python -m venv .venv
source .venv/bin/activate        # On Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt

3. Initialize Local SQLite Database & Run Desktop Preview
python src/main.py

4. Package for Mobile
 * Using Kivy (Buildozer — Android):
   buildozer init
buildozer -v android debug

 * Using BeeWare (Briefcase — Android/iOS):
   briefcase create
briefcase build
briefcase run

7. Development Methodology & Operations
 * Agile Delivery (Scrum/Kanban): Iterative sprints starting with MVP (single-platform HTTP scraping + SQLite + local notifications), followed by adaptive multi-platform parsing and statistical outlier tuning.
 * ITIL-Inspired Maintenance: Structured error logging (error_logs), parser health checks to detect breaking HTML changes on target sites, and controlled schema migrations for SQLite upgrades.
