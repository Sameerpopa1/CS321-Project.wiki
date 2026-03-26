****1) Create Stock Alert System****

a) This feature lets casual/beginner investors set and save stock price alerts for
future monitoring. Users input a ticker and a target price/condition via a
dashboard form. The system validates the ticker, saves the alert, and monitors
the price via a stock data API. This automation eliminates manual checking and
gives users better control over price monitoring.

b) The rationale for its position is that this is the core requirement of the product
because it directly solves the main user problem: missing stock price movements
due to manual tracking.

c) Dependent on access to stock price data, database storage and stock ticker
validation

****2) View Watchlist Dashboard****

a) This feature provides users managing multiple alerts a dashboard to quickly view
all tracked stocks, their target prices, and alert statuses in one organized list. It
helps users understand their monitored positions without navigating multiple
screens.

b) The rationale for its position is that once alerts are created, users need a central
interface to review and manage them. Wi
thout a dashboard, the system would
feel incomplete and difficult to use.
c) Dependent on alerts already being stored and accessible from a database

****3) Edit or Remove Existing Alerts****

a) This feature enables users to update or delete existing stock alerts, catering to
users whose interests or target prices change. Users modify an alert via the
dashboard, choosing to edit the ticker, price, condition, or delete it. Clear edit and
delete options and confirmation are necessary. This flexibility makes the
application practical, as users frequently revise or cease stock tracking.
b) The rationale for its position is that a useful tracking system must support
change. Users should not have to recreate alerts from scratch every time their
goals shift.

c) Dependent on the watchlist dashboard being set up and an existing alert record

****4) Choose Notification Method****

a) Users can select their preferred alert delivery method (email, SMS, push
notification) when setting up or modifying a stock alert. This preference is stored
and used by the notification service when the target condition is met. The feature
provides personalization and convenience, offering users control over their
notification channel.

b) The rationale for its position is that the notification delivery is central to the
usefulness of the product. However, it is ranked below the core alert creation and
management flow because the system can still demonstrate MVP value with one
working notification method first.

c) Dependent on creation of alert system, stored user preferences and integration
with at least one notification service