****UI layer**** - **Dong(100%)**
I was responsible for building the UI layer of the application.

I developed the initial MVP version of the website using the core frontend files:
- index.html
- style.css
- script.js

Using these files, I designed and implemented the overall structure and layout of the website.

The UI includes:
- Main dashboard layout
- Navigation bar and page organization
- Search bar interface
- Favorites view and toggle interaction
- Contact modal
- Back button navigation between views


- Layered Architecture Diagram 

****Business layer**** - **Tobi(50%) and Nancy(50%)**

****Database layer**** - **Sameer(50%) and Tugce(50%)**
* Designed and implemented the entire persistence layer based on the three-layer architecture defined in the Deliverable 04 instructions and the class diagrams produced during Sprint 2 planning.

* StockApiClient.js wraps the Alpha Vantage REST API with two methods, getQuote and getOverview, and includes a 60-second in-memory cache to conserve the
25 daily free tier requests. Designed based on the need to separate external API access from Firestore access into its own class.
* StockRepository.js handles all Firestore read and write operations for the stocks collection with methods findAll, findById, findBySector, and save. Designed based on the stock data model established in Sprint 1.

* AlertRepository.js handles all Firestore operations for the per-user alerts subcollection at users/{userId}/alerts with methods save, findAll, delete, and deleteAll. Designed to match the alert data structure used in the business logic layer written by the team.

* FavoritesRepository.js handles all Firestore operations for the per-user favorites subcollection at users/{userId}/favorites with methods findAll, exists, save, and delete. Designed to support the toggleFavorite logic in the FavoritesService.

* firebase-config.js initializes the shared Firestore connection used by all three repository classes.