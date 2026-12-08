This project is a clean room reimplementation of an Android budgeting/financial planning app that shall not be named.

The reference behaviour:

- Display a prominent header visible throughout the app, indicating the user's balance in "All accounts" - under it in large numbers: the total balance of all accounts in `currency-format`
- Left of that header is a user account menu, which when pressed, opens a sidebar that flies out from the Left
- Right of the header is a context-aware icon that changes based on the currrent tab the user is on
- At the bottom of the screeen are 5 total "tabs"/screen icons: Accounts, Categories, Transactions, Budget, Overview
- On the Accounts tab:
    1. The context button becomes a plus sign, tapping it opens a flyout menu from the bottom titled New account with the options: Regular (Cash, card, ...), Debt (Credit, mortgage, ...), Savings (Savings, goal, ...)
	    - Pressing regular opens a New account screen with a done button at the top right, a name input (focused by default), a right-aligned rounded rectangle with a yellow background color and a credit card icon, followed by several menu options:
		    1. Type: default Regular, pressing it opens a flyout menu from the bottom titled Typ with identical options to the new account flyout
			2. Account currency: defaults to the default currency set in settings, opening it opens the currency selector matching settings.
			3. Description: Optional freetetxt input
			4. Balance section with an "Account balance" of 0, "Credit limit" of 0, and a toggle "include in total balance"
			5. Pressing on Account balance opens a `number-input` panel from the bottom with rounded rectangle buttons (with one exception), laid out as such:
			    - "Account balance" title - under it in large numbers: 0 `currency-format`ted - on its own row
				- 2 large buttons: CREDIT / BALANCE (latter selected, green)
				- numeric input panel with buttons in a 4x5 grid in this order: ÷, 7, 8, 9, ⌫, ×, 4, 5, 6, the top of a 3-rowspan-tall checkmark button background-colored the same as the rounded rectangle from earlier (exception), -, 1, 2, 3, midle of checkmark button, place of the icon, +, 2-colspan-wide 0, "deciaml separator" button (likely matches `currency-format`), bottom of the checkmark button
				- typing appends only, ⌫ deletes the last entered symbol, no direct number input possible
			6. Pressing credit limit opens an identical `number-input` panel, except the CREDIT / BALANCE buttons are missing
		- Pressing the rounded rectangle with the credit card icon opens an "Accont icon" screen with its own done button, a larger verion of the square under the title with the icon and background color, and two tabs: Icon, Color
		    1. The icon tab is a list of unlabelled, uncategorized icons for various thuings, currencies, activites, places, etc. in arbitrary order
		    2. The color tab lists roughly 36x5+2 color swatches in semi-random order with rough hue and darkness grouping, some that make the icon in front of it completely illegible, or hard to read, the default yellow color included
	2. The secreen displays to tabs:
	    - The first thab is Accounts, which shows a left-aligned Accounts heading with a sum of all accounts right-aligned, grey at 0, red if negative, green if positive (no sign) in `currency-format` folllowed by a group of various account type headings and account names/balances
	        1. Headings: Accounts (presumably combines regular and debt), Savings, Archicve (a collapsed section)
- At the top of the left sidebar is the name of the app, its icon, and when it made the last cloud backup, indicated by a cloud icon and "Today, HH:MM" for a recent backup
- Below that is a divider, followed by thse menu items: Profile, Settings, Data, Rate us, Support, About
- Profile opens the Profile menu showing:
    1. a "synchronization" menu item with the previously shown icon and date - pressing on it initiates a sync with the date changing to "synchronization..." and presumably, at some point, finishing a cloud backup to an unspecified location
	2. a profile section which indicates:
	    - the user's subscription/support level - disabled if the user has already bought a lifetime licese, but likely offers paid subscription/donation options when enabled
		- the user's e-mail address - when pressed opens a dialog with inputs for the current password and another e-mail, cancel and change buttons, likely an e-mail change mechanism
		- and a sign out button, whic hasks for confirmation, saying "data sync and other featuires of the premium version will be disabled" and buttons cancel and sign out
	3. and a delete button - which asks for confirmation "all your transactions, accounts and categories will be deleted, this action cannot be undone" + a copy of the sign out button text, cancel and delete buttons
- Settings opens the Settings menu with the following options:
    1. Langauge - defaults to Default and offers several translations for the app
	2. Theme - defaults to Default - when pressed opens a Theme menu showing:
	    - Theme: defaults to Default, when pressed opens a dialog titled Theme with 3 choices: Light, Dark, Default
		- Black theme: single toggle, likely an AMOLED black setting
		- Color: a separate section showing a 3x5 grid of predefined colors, from top left: dark pink, purple, dark blue, blue, light blue, light cyan, dark cyan, lime, green-yellow, yellow, 3 shades of orange from lighter to darker, red and brown
	3. Startup screen: defaults to Accounts, opens a Startup screen dialog with the radio options: Accounts, Categories, Transactions, Budget, Overview, one button: OK
	4. Budget: simple toggle - likely enables the budgeting feature and shows/hides the connected navigation tab
	5. Passcode: defaults to Immediately, has a toggle but the item itself is clickable, when off, toggles on by tap. Once on, tap opens a Require pascode modal with the radio options: Immediately, After 30 seconds, After 3 minutes, After 10 minutes - toggle likely enables needing a passcord/pin/fingerprint to open the app, and this sets the timeout for reauthentication after leaving the app
	6. Notifications: defaults to 20:00, has a toggle but the item itself is clickable, when off, toggles on by tap. Once on, tap opens a native Android time input modal named Notifications, buttons Cancel and OK - likely notifies the user of upcoming transactions for the folowing day at the specified time, or tells the user to record their transactions, not tried, left off
	7. Default currency - default unknown, Hungarian forint - Ft selected - pressing on it opens a dialog with a scrollabble list "Default currency" with tabs under it:
	    - Main currencies: Radio buttons, options with currency symbols aligned to the right on each row - Australian dollar $, British pound £, Canadian dollar $, Chinese yuan ¥, Euro €, Japanese yen ¥, Russian ruble ₽, Swiss franc fr., United States dollar $
		- Other currencies: alphabetical list of other currencies with their symbols, from Afghan afghani, Albanian lek, Algerian dinar, ..., Yemeni rial, Zambian kwacha, Zealand dollar
		- Cryptocurrencies: Alpabetical list of tickers, from Aave (AAVE), Aerodome Finance (AERO), Algorand (ALGO), Aptos (APT), ..., XinFin Network (XDCE), Zcash (ZEC), sUSDS (SUSDS)
		- Precious metals: Gold Gram (XAUg), Gold Ounce (XAU), Palladium Gram (XPDg), Palladium Ounce (XPD), Platinum Gram (XPTg), Platinum Ounce (XPT), Silver Gram (XAGg), Silver Ounce (XAG)
	8. Currency format: opens ascrollable modal with ~15 different options for positioning of the currency label (front before/after negative sign, back), thousands separator (space, period, comma), decimal separator (comma, period) - sets `currency-format`
	9. First day of the week - defaults to Monday, opens a First day of week dialog with the radio options: Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday, OK button
	10. First day of the month - defaults to 1, opens a First day of month dialog with options 1 through 30