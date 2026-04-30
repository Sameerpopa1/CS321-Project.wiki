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

Responsible for the entire business logic layer for our StockScope app. Looking at the original code, noticed all the logic was just sitting inside button click handlers which isn't how a proper 3-layer architecture is supposed to work. Decided to pull all of that out and put it where it actually belongs to the application layer.

Service Classes:

Built three service classes from scratch.
For AlertService, we built out the whole price alert system. Tobi wrote the ticker validation that checks for 1-5 uppercase letters using regex, price validation that makes sure the number is real and greater than zero, and combined both into a single validateAlertForm function so the UI just gets back a clean errors object and knows exactly what to show the user. Tobi also wrote the functions to add, get, remove, and clear all alerts. The whole thing is set up so when the backend team connects the database, it just slots right in.

For FavoritesService, Tobi handled all the watchlist logic. Tobi wrote functions to get a user's favorites, check if something is already favorited, add and remove individual favorites, and a toggleFavorite function that handles the add/remove decision automatically and just returns true or false for the new state. Before this, the original code was just doing stock.favorite = !stock.favorite directly in a button handler which mixes UI and logic together.

For StockService, Tobi and Nancy handled all the stock data and filtering. I wrote functions to get all stocks, get a single stock by ID, filter by sector, search by ticker or name or sector, and sort alphabetically. The search supports exact ticker matching and partial matching on name and sector which is what makes the search bar actually useful.

Stock Price Alert Feature:
Tobi and Nancy also built the full price alert feature on the UI side. The sidebar has a form where you pick a ticker, set a target price, choose whether you want an alert when it goes above or falls below that price, and pick how you want to be notified email, SMS, or push. The ticker field validates in real time as you type so you get feedback immediately. When you successfully set an alert it shows up as a tag in a banner at the top of the page showing the ticker, an arrow for direction, the price, and the notification method. You can remove individual alerts or clear all of them at once. Tobi also built a quick alert shortcut inside the stock detail view so you can set an alert for whatever stock you're looking at without going back to the sidebar.

Design Diagrams:
Tobi and Nancy put together the design diagrams for the business logic layer. We made a conceptual class diagram that maps out the main entities Stock, Alert, Favorite, and User  and how they relate to each other based on our use cases and user stories. we made a detailed class diagram for all three service classes showing the full method signatures, parameter types, return types, and visibility modifiers. we also made a sequence diagram that walks through exactly what happens when a user sets a price alert, from the button click, through the validation in AlertService, down to the database, and back up to the confirmation message on screen.

Refactoring the Original Code:
On top of the new service files I also refactored script.js to actually call the service layer instead of doing everything inline. We rewrote renderStocks to take a stocks array as a parameter instead of filtering on its own, updated all the sector links, search, and favorites handlers to go through the service methods, and replaced the two separate validation functions that were in the original with the unified validateAlertForm from AlertService.

Handoff to Backend:
Since our team split up the database and API work separately, Tobi set everything up so the backend just needs to swap in real database calls inside the service functions. The method names and return shapes stay the same so nothing on the UI side has to change when we connect real data.


****Database layer**** - **Sameer(50%) and Tugce(50%)**
* Designed and implemented the entire persistence layer based on the three-layer architecture defined in the Deliverable 04 instructions and the class diagrams produced during Sprint 2 planning.

* StockApiClient.js wraps the Alpha Vantage REST API with two methods, getQuote and getOverview, and includes a 60-second in-memory cache to conserve the
25 daily free tier requests. Designed based on the need to separate external API access from Firestore access into its own class.
* StockRepository.js handles all Firestore read and write operations for the stocks collection with methods findAll, findById, findBySector, and save. Designed based on the stock data model established in Sprint 1.

* AlertRepository.js handles all Firestore operations for the per-user alerts subcollection at users/{userId}/alerts with methods save, findAll, delete, and deleteAll. Designed to match the alert data structure used in the business logic layer written by the team.

* FavoritesRepository.js handles all Firestore operations for the per-user favorites subcollection at users/{userId}/favorites with methods findAll, exists, save, and delete. Designed to support the toggleFavorite logic in the FavoritesService.

* firebase-config.js initializes the shared Firestore connection used by all three repository classes.