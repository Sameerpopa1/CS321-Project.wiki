Sprint 1 delivered a hardcoded frontend with five files — index.html, style.css, script.js, README.md, and LICENSE. All stock data, alerts, and favorites lived in memory and were lost on every page refresh. Validation logic was written directly inside button click handlers in script.js.

****Business Logic Layer****

Added in Sprint 2. Validation logic for tickers and prices was moved out of the button click handlers in script.js into dedicated service classes. Alert management, favorites toggling, and stock filtering were also extracted from the UI into AlertService, FavoritesService, and StockService respectively. No changes were made to the UI to accommodate this — the service functions were designed to slot in without modifying existing code.

****Database Layer****

Added in Sprint 2. The hardcoded stocks array, in-memory alerts array, and missing favorites persistence were all replaced with Firebase Firestore. Live stock prices and company metadata are now fetched from the Alpha Vantage API. Alerts and favorites are stored as per-user subcollections in Firestore so they persist across sessions.