
During Sprint 1, our main challenge was structuring the frontend so that all components worked together without a backend. Managing the show/hide transitions between the list view and detail view required careful DOM manipulation to avoid conflicts. Validating user input on the alert form entirely on the frontend also required extra attention to make sure error messages appeared and cleared correctly. Additionally, keeping the three files in sync as we added new components was an ongoing coordination challenge across the team.

index.html defines the full page structure including the header, navigation, sidebar with price alert form, watchlist, stock detail view, active alerts banner, and footer.
style.css contains all visual styles for the dashboard including stock cards, detail view, alert form, alerts banner, and responsive breakpoints for mobile and tablet.
script.js handles all interactivity including rendering stocks, detail view transitions, alert form validation, adding and removing alerts, and rendering active alerts as dismissible tags.

Our MVP currently demonstrates the GUI flow of the watchlist feature. Users can view stocks on the watchlist, open a stock detail page, and navigate back to the overview screen. This reflects the storyboard transitions we designed earlier.

The current implementation focuses on the user interface and interaction flow rather than full functionality. Features such as live search, login, alerts, and backend/database integration have not been implemented yet, as they are planned for the final sprint. 