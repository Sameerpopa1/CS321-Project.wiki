**JavaScript** was used as the primary programming language for all layers of the application including the UI, business logic, and database layers.

**HTML** and **CSS** were used for the front end structure and styling established in Sprint 1.

**Firebase Firestore** is the NoSQL cloud database used to persist user-specific data including the stock watchlist, price alerts, and favorites. Firestore organizes alerts and favorites as subcollections under each user document at users/{userId}/alerts and users/{userId}/favorites.

**Firebase Web SDK v10** is used to connect to Firestore from the browser using ES module imports loaded from the Google CDN.

**Alpha Vantage API** is a NASDAQ-licensed financial data provider used to fetch live stock quotes and company overview information. The free tier provides 25 requests per day and 5 per minute.

**ES Modules** are used for all import and export statements across the database and business layers. This required adding type="module" to the script tag in index.html.


