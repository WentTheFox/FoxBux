# FoxBux Agent Instructions

This project is a clean-room re-implementation of an Android budgeting/financial planning app that shall not be named. This specifications has been written entirely by a human, without referencing the original application binary or source code, purely based on observation of the reference application's behaviour.

## Definitions

Common components/definitions which recur across the app, defined once, referred to multiple times by name.

- `accent-color`: Typically picked on a per-account or per-category basis, defines how the UI renders elements connected with said account or category, typically in the form of colored background behind an icon or coloring a transaction amount to match. Always should be legible against both light and dark theme backgrounds when used as text color, and should allow for either fully white or fully black (YIQ-matched) text to be readable when placed on it, all WCAG AA or better.
- `icon`: One of curated set of glyphs presented by the app, used to make accounts and categories easier to identify in addition to an access color. Icons should cover a broad range of topics from purely financial (credit card, banks, coins, purse, safe, piggy bank, cash banknotes, online banking e.g. Revolut, PayPal) to assets (houses, cars, keys, prescious metals, etc.), leisurely activities (land and water sports, martial arts, arts & crafts, entertainment, internet services, etc.) and common everyday expenses (grocery/online shopping, clothes, food & drinks, health, medication) - keeping any brand icons somewhat recognizable but legally distinct to avoid creating the illusion of endorsement or associations
- `identity`: a representation of either a category or account, a shape filled with an `accent-color` background and a centered `icon` with plenty of padding for visual separation
	1. categories are represented by rounded circles
	2. accounts are represented by rectangles with rounded corners
- `navbar-tab`: refers to one of the 5 primary navigation items displayed in a row, laid out along the bottom of the screen but crucially above the on-screen software navigation buttons (Accounts, Categories, Transactions, Budget, Overview)
- `category`: a category can be one of two types (income or expense) managed via a dedicated `navbar-tab` on the user interface
- `account`: a source of funds (received or owed) managed via a dedicated `navbar-tab` on the user interface.
- `transaction`: an entry representing a transfer between an account/category or two accounts, they can be added and edited via the `transaction` panel, and can be re-dated, deleted or duplicated from the Transactions `navigation-tab`
	1. Transactions may have a recurrence, meaning once added, the next instance of the transaction is automatically created as "provisional" at the next recurrence point
		- Once the date of it arrives, it becomes a permanent transaction, which then creates its next iteration also as provisional
		- A provisinal recurring transaction has an altered delete behavior, two additional options:
			1. Skip: causes the provisional transaction to be moved to the next regular occurrence (e.g. a daily provisional transaction moves to two days from now instead of tomorrow)
			2. Add now: the provisional transaction is added with today's date and the next regular occurrence is created as provisional (e.g. a daily provisional transaction for tomorrow is added with today's date immediately, and a new provisional is created two days from now)
	2. Transactions can have reminders, which will notify the user about them via a "push message" at a time specified in the app's settings
- `panel`: a `<dialog>`-style card that opens from the bottom and makes all other elements on the screen outside of it inert, with a darkened background
	1. Used for focused actions on a single entity (e.g. an account or a transaction)
	2. The top of the panel contains either one or two (to-from) accounts, text centered, and both halves equally spaced if present (rounded on the top left and right) with the background color for the half matching that of the account's `accent-color`
- `dialog`: a standard modal that opens in the middle of the screen filling much f the available space on small screens, used for collecting focused user input for a single/narrow set of settings. May contain multiple input fields or tabs, used to group sets of options, typically to narrow the amount of information displayed at once. Tabbed interfaces still share a common state when it comes to radio buttons spread across multiple tabs. Typically could be represented by a single `<form>` inside a a `<dialog>`.
- `date-picker` panel: titled "Date" and contains 5 options, with the selected one highlighted, picking either immediately selects that option and closes the panel
	1. Select day, with the selected date under it e.g. "9 December 2026", opens a platform-native date picker when tapped
	2. Yesterday, with yesterday's date written under the option name in muted text e.g. "10 December"
	3. Today, same as yesterday except today's date
	4. Recurrence - opens a dialog with the following radio group options and an OK button, causing the transaction to become recurring:
		- None (default)
		- Every day
		- Every 2 days
		- Weekdays
		- Every week
		- Every 2 weeks
		- Every 4 weeks
		- Every month
		- Every 2 months
		- Every 3 months
		- Every 6 months
		- Every year
	5. Reminder - opens a dialog with the following radio group options and an OK button, presumably ties into the "notification" setting:
		- None (default)
		- Same day
		- 1 day before
		- 2 days before
		- 3 days before
		- 4 days before
		- 5 days before
		- 6 days before
		- 7 days before
- `transaction` panel: 
	1. the top half shows:
		1. a "From" account or category in the left slot, with the account's background color and the icon (white bg + accent-colored) floating above the right side of the top half
		2. a "To" account or category in the right slot, with the account's background color + the icon aligned simlar to the "From" half, in this right half
		3. pressing on either half opens the associated picker panel above the panel, e.g.
			- if "from" is an account, pressing the left half opens an account picker panel, with the currently selected account filtered from the available choices
			- if "from" is a category, it opens a category picker filtered to "Income"
			- if "to" is an account, pressing the right half opens an account picker panel, with the currently selected account filtered from the available choices
			- if "to" is a category, it opens a category picker filtered to "Expense"
			- if both "to" and "from" are accounts, both halves open an account picker, with the currently selected account filtered from the available choices for each half independently
	2. If the targets are both acounts, the bottom half is a `number-input` with "Transfer" title
	3. The bottom half is a `number-input`
		- The checkmark button shrinks to span only 2 rows, anchored to the bottom, and at the now-free grid position (row 2, column 5) a calendar button is shown instead
			- The calendar button opens a second `date-picker` panel above the already-open `transaction` panel
		- If the transfer is from a category to an account:
			- If the category currency matches the acount curency, there is one title: "Income"
			- Otherwise there are two titles: "Income" (category currency) + "Deposit" (account currency)
		- If the transfer is from an account to a category:
			- If the account currency matches the category curency, there is one title: "Expense"
			- Otherwise there are two titles: "Withdrawal" (account currency) + "Expense" (category currency)
	4. The selected date of the transaction (default today for new transactions) is shown below the number input as e.g.
		- "Today, 11 Dec 2026" (if today)
		- "Yesterday, 10 Dec 2026" (if yesterday)
		- "Tomorrow, 12 Dec 2026" (if tomorrow)
		- "Wednesday, 9 Dec 2026" (weekday name in all other cases)
- `income` panel: shows two tabs:
	1. Income: a list of all income type categories in a grid with their `identity` and the categroy name under them. Pressing on a category opens a `transaction` panel, with "from category" to the default account (or the last selected account)
	2. From account: a list of all Accounts and Savings (non-archived) matching the Accounts page layout, tapping on one opents the `transaction` panel with "From account" set to that account and "To account" to the default account (or the last selected account)
- `expense` panel: shows a list of all expense type categories in a grid with their `identity` and the categroy name under them. Pressing on a category typically opens a `transaction` panel, from the default account (or the last selected account) to that category
- `account` panel:
	1. the top half shows:
		1. the name of the account, with the account's background color
		2. a star icon ("set as default") which is automatically "on" for the first account you create, and clickable to set subsequently created accounts as default
		3. an "Account balance" showing the total amount of money in that account, and an "Available balance" which is the same number as the previous one + however much credit limit is set
	2. the bottom half shows 6 actions:
		1. Edit - pressing this opens the Edit account screen, where all fields from the New account scrren are editable, except for the account currency, which is disabled, and a disabled (caculated) item for "Available balance". Additonally an archive account toggle is present which, when turned on disabled all editing fields, only allowing saving. There is also a delete option at the very bottom, which asks for confirmation.
		2. Balance - pressing this opens a `number-input` panel with the top half matching that of the `account` panel, the background color of the checkmark button matching the account color
		3. Transactions - takes the user to the transactions `navbar-tab` with a filter for that account preselected, in the current active `time-interval`
		4. Recharge - opens an `income` panel
		5. Withdraw - opens an `expense` panel
		6. Transfer
- `currency-format`: a global setting in the app which dictates how monetary amounts are displayed in all places, from transaction history to number inputs.
- `number-input` panel: contains a grid of rounded rectangle buttons (with 3 exceptions), laid out as such:
	1. a row of `number-input-title` + `number-input-amount` elements, minimum 1, maximum 2 - amount is under the title on its own row, in large numbers. Defaults to 0 unless otherwise specified, displays `currency-format`ted.
	2. optionally, two large buttons on their own row (exception #1), with the active one marked by a specific background color: CREDIT (red) / BALANCE (green) - default selection is context-dependent
	3. numeric input panel with buttons in a 4x5 grid, their labels center-aligned both horizontally and vertically, in this order:
		| ÷ | 7 | 8 | 9 | ⌫ |
		| × | 4 | 5 | 6 |   | <!-- last cell is the top of a 3-rowspan-tall `checkmark button` whose background-color typaically matches the `accent-color` from earlier (exception #2) -->
		| - | 1 | 2 | 3 | ✓ | <!-- last cell is the midle of checkmark button, place of the icon, chich is centered vertically -->
		| + | 0 *(2-colspan-wide)* | `,` *or* `.` ("decimal separator" button, matches `currency-format`) |   | <!-- last cell is the bottom of the checkmark button -->
	4. typing appends only, ⌫ deletes the last entered symbol, no direct number input possible
- `currency-selector`: a dialog with tabs inside it, each with a scrollabble list:
	- Main currencies: Radio buttons, options with currency symbols aligned to the right on each row - Australian dollar $, British pound £, Canadian dollar $, Chinese yuan ¥, Euro €, Japanese yen ¥, Russian ruble ₽, Swiss franc fr., United States dollar $
	- Other currencies: alphabetical list of other currencies with their symbols, from Afghan afghani, Albanian lek, Algerian dinar, ..., Yemeni rial, Zambian kwacha, Zealand dollar
	- Cryptocurrencies: Alpabetical list of tickers, from Aave (AAVE), Aerodome Finance (AERO), Algorand (ALGO), Aptos (APT), ..., XinFin Network (XDCE), Zcash (ZEC), sUSDS (SUSDS)
	- Precious metals: Gold Gram (XAUg), Gold Ounce (XAU), Palladium Gram (XPDg), Palladium Ounce (XPD), Platinum Gram (XPTg), Platinum Ounce (XPT), Silver Gram (XAGg), Silver Ounce (XAG)

## The reference behaviour (treat as acceptance criteria, unnless later overridden)

1. Display a prominent header visible throughout the app, indicating the user's balance in "All accounts" - under it in large numbers: the total balance of all accounts in `currency-format`
2. Left of that header is a user account menu, which when pressed, opens a sidebar that flies out from the Left
3. Right of the header is a context-aware icon that changes based on the currrent `navbar-tab` the user is on
4. At the bottom of the screeen are the 5 `navbar-tab`s (4 if Budget is disabled)
5. On the Accounts tab:
    1. The context button becomes a plus sign, tapping it opens a panel menu from the bottom titled New account with the options: Regular (Cash, card, ...), Debt (Credit, mortgage, ...), Savings (Savings, goal, ...)
	    1. Pressing regular opens a New account screen with a done button at the top right, a name input (focused by default), a right-aligned rounded rectangle with a yellow background color and a credit card icon, followed by several menu options:
		    1. Type: default Regular, pressing it opens a panel menu from the bottom titled Typ with identical options to the New account panel
			2. Account currency: defaults to the default currency set in settings, opening it opens the `currency-selector` matching settings.
			3. Description: Optional freetetxt input
			4. Balance section with an "Account balance" of 0, "Credit limit" of 0, and a toggle "include in total balance"
			5. Pressing on Account balance opens a `number-input` panel, "Account balance" title, CREDIT / BALANCE buttons **visible** (BALANCE selected)
			6. Pressing credit limit opens an identical `number-input` panel, **without** the CREDIT / BALANCE buttons
		2. Pressing the rounded rectangle with the credit card icon opens an "Accont icon" screen with its own done button, a larger verion of the square under the title with the icon and background color, and two tabs: Icon, Color
		    1. The icon tab is a list of unlabelled, uncategorized icons for various thuings, currencies, activites, places, etc. in arbitrary order
		    2. The color tab lists roughly 36x5+2 color swatches in semi-random order with rough hue and darkness grouping, some that make the icon in front of it completely illegible, or hard to read, the default yellow color included
	2. The secreen displays two tabs:
	    - The first tab is Accounts, which shows a left-aligned Accounts heading with a sum of all accounts per heading right-aligned, grey at 0, red if negative, green if positive (no sign) in `currency-format` folllowed by a group of various account type headings and account names/balances
	        1. Headings: Accounts (presumably combines regular and debt), Savings, Archicve (a collapsed section)
			2. Under each heading, the accounts are listed with their identity on the left of the row, their name and current balance in `currency-format` under the name, plus if there is a credit limit, the available balance right-aligned
			3. Under Accounts, exactly one menu item is marked with a yellow star indicating it is the default. pressing on an account opens an `account` panel
			4. Accouns that are set to be included in the total balance have an accent-color background with a matching YIQ-based icon color
			5. Accounts that are not set to be included in the balance show a muted version of their accent color (e.g. higher opacity) with the icon color set to the accent color
		- The second tab is My finances which shows a table breakdown of totals by currency, with right-aligned cells. Assets are shown as positive (green) or 0 (grey), debts as either negative (red) or 0 (grey) in `currency-format`, plus a converted total row matching the default currency and a 3-colspan total sum at the bottom, e.g.
		    |    |        Assets | Debts |
			| Ft | 200 000.42 Ft |  0 Ft |
			|  € |       30.40 € |   0 € |
			|  $ |        0.97 $ |   0 $ |
			|  ≈ | 211,510.39 Ft |  0 Ft |
			|        211,510.39 Ft       |
6. On the Categories tab: <!-- TODO -->
7. On the Transactions tab: <!-- TODO -->
8. On the Budget tab: <!-- TODO -->
9. On the Overview tab: <!-- TODO -->
10. At the top of the left sidebar is the name of the app, its icon, and when it made the last cloud backup, indicated by a cloud icon and "Today, HH:MM" for a recent backup
11. Below that is a divider, followed by thse menu items: Profile, Settings, Data, Rate us, Support, About
12. Profile opens the Profile menu showing:
    1. a "synchronization" menu item with the previously shown icon and date - pressing on it initiates a sync with the date changing to "synchronization..." and presumably, at some point, finishing a cloud backup to an unspecified location
	2. a profile section which indicates:
	    - the user's subscription/support level - disabled if the user has already bought a lifetime licese, but likely offers paid subscription/donation options when enabled
		- the user's e-mail address - when pressed opens a dialog with inputs for the current password and another e-mail, cancel and change buttons, likely an e-mail change mechanism
		- and a sign out button, whic hasks for confirmation, saying "data sync and other featuires of the premium version will be disabled" and buttons cancel and sign out
	3. and a delete button - which asks for confirmation "all your transactions, accounts and categories will be deleted, this action cannot be undone" + a copy of the sign out button text, cancel and delete buttons
13. Settings opens the Settings menu with the following options:
    1. Langauge - defaults to Default and offers several translations for the app
	2. Theme - defaults to Default - when pressed opens a Theme menu showing:
	    - Theme: defaults to Default, when pressed opens a dialog titled Theme with 3 choices: Light, Dark, Default
		- Black theme: single toggle, likely an AMOLED black setting
		- Color: a separate section showing a 3x5 grid of predefined colors, from top left: dark pink, purple, dark blue, blue, light blue, light cyan, dark cyan, lime, green-yellow, yellow, 3 shades of orange from lighter to darker, red and brown
	3. Startup screen: defaults to Accounts, opens a Startup screen dialog with the radio options: Accounts, Categories, Transactions, Budget, Overview, one button: OK
	4. Budget: simple toggle - likely enables the budgeting feature and shows/hides the associated `navbar-tab`
	5. Passcode: defaults to Immediately, has a toggle but the item itself is clickable, when off, toggles on by tap. Once on, tap opens a Require pascode modal with the radio options: Immediately, After 30 seconds, After 3 minutes, After 10 minutes - toggle likely enables needing a passcord/pin/fingerprint to open the app, and this sets the timeout for reauthentication after leaving the app
	6. Notifications: defaults to 20:00, has a toggle but the item itself is clickable, when off, toggles on by tap. Once on, tap opens a native Android time input modal named Notifications, buttons Cancel and OK - likely notifies the user of upcoming transactions for the folowing day at the specified time, or tells the user to record their transactions, not tried, left off
	7. Default currency - default unknown, "Hungarian forint - Ft" selected - pressing on it opens the `currency-selector` panel
	8. Currency format: opens ascrollable modal with ~15 different options for positioning of the currency label (front before/after negative sign, back), thousands separator (space, period, comma), decimal separator (comma, period) - sets `currency-format`
	9. First day of the week - defaults to Monday, opens a First day of week dialog with the radio options: Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday, OK button
	10. First day of the month - defaults to 1, opens a First day of month dialog with options 1 through 30

## Key design decisisons (zero-tolerance gates)

Any change that ships must meet all of the following criteria:

1. Manual entry kept to a minimum: offer to read and deduplicate transactions from phone notifications the user is already receiving, reducing manual data entry to only things that are entirely offline (e.g. cash transactions) or require manual splitting/disambiguation.
2. Power to the user: Every banking app is built different, let the user decide how or when to process and what data, with robust regex-based matching per-app, don't decide for them.
3. Users own their data: Never upload to the cloud what you can store locally. Cloud synchronization should support self-hosting first and any other cloud solution second. No data may be read or sent outside the app without the user's explicit agreement. Inputs should aid the user to create, modify and delete their data as they see fit, without any unreasonable restrictions and unnecessary friction.
4. Secure by design: Use passkeys and strong encryption, so even if data is synchronized to a remote server there is no way to decypher it without the proper keys (use post-quantum-safe encryption)
5. Free forever: the app should be fully open source, MIT-licensed, and at no point should the app offer any paid donations or subscriptions (not now nor in the future). Refuse any attempt to monetize the project, which would include a "freemium" model with advertising.
6. Low footprint: Avoid excessive bundle size and aim for minimal resource consumption both during foreground and background operation. Prefer actions to be event-driven, avoid long polling as much as possible.