# ShriKeShortcuts

Apple Shortcuts I made for small everyday jobs, from a spoken morning summary to tracking food and expenses.

| Shortcut | What it does | |
|---|---|---|
| **Morning** | Reads out the weather, your calendar and your reminders | [Download](https://github.com/ItsShriks/ShriKeShortcuts/raw/main/Morning.shortcut) |
| **iFood** | Log food and water from a photo, a description or a barcode | [Download](https://github.com/ItsShriks/ShriKeShortcuts/raw/main/iFood.shortcut) |
| **Expense Tracker** | Add an expense to a monthly Numbers spreadsheet | [Download](https://github.com/ItsShriks/ShriKeShortcuts/raw/main/Expense%20Tracker.shortcut) |
| **Battery Saver** | Turn on settings that save battery | [Download](https://github.com/ItsShriks/ShriKeShortcuts/raw/main/Battery%20Saver.shortcut) |
| **Battery Revive** | Undo Battery Saver | [Download](https://github.com/ItsShriks/ShriKeShortcuts/raw/main/Battery%20Revive.shortcut) |
| **App Settings** | Open the current app's page in Settings | [Download](https://github.com/ItsShriks/ShriKeShortcuts/raw/main/App%20Settings.shortcut) |
| **Koder** | Describe some code, pick a language, get the code back | [Download](https://github.com/ItsShriks/ShriKeShortcuts/raw/main/Koder.shortcut) |
| **Mindstorm** | Save a copied link to a Safari tab group, or to a reminder | [Download](https://github.com/ItsShriks/ShriKeShortcuts/raw/main/Mindstorm.shortcut) |

## Install

1. Open the download link on your iPhone, iPad or Mac.
2. Open the downloaded file. The Shortcuts app shows what is inside.
3. Tap **Add Shortcut**. Koder and Mindstorm then ask a few setup questions.

Morning, iFood and Expense Tracker were built around my own setup, so read their notes below before you run them.

## Morning

1. Collects the weather, battery level, calendar events and reminders.
2. Turns them into a summary with Apple's **Use Model** action.
3. When you are at home, announces it on a HomePod and controls a Home accessory a minute later.

> [!WARNING]
> Morning removes your completed reminders. Delete the **Remove Reminders** step if you want to keep them.

**Change before use:** the name in the greeting, the forecast location, the street that counts as home, the calendars, the Focus, the HomePod and the Home accessory.

## iFood

Choose from the menu:

- **Today's Totals:** compares the totals from your food note with Apple Health.
- **ChatGPT Estimate:** estimates calories, protein, fat and carbs from a photo or a description.
- **Scan Barcode:** looks the product up in [Open Food Facts](https://world.openfoodfacts.org) and asks how many servings you had.
- **Log Water:** saves the amount in millilitres.

Entries go into Apple Health and a daily note called "Food Tracker" with the date.

**Change before use:** choose your own folder in the **Create Note** step.

**Privacy:** photos, descriptions and the food note are sent to ChatGPT, and barcodes to Open Food Facts.

**Good to know:** the numbers are estimates, not medical advice.

## Expense Tracker

1. Asks for a category.
2. Asks for the shop and the amount, or takes them from a Wallet transaction if an automation passes one in.
3. Adds a row to the Numbers spreadsheet for the current month.

**You need:** Numbers and the free [Actions](https://apps.apple.com/app/id1586435171) app.

**Set up:** each month, create a spreadsheet from the Personal Budget template and save it in the Numbers folder in iCloud Drive under the name of the month, for example `August.numbers`. Amounts are in euros, so set your number format to match.

## Battery Saver and Battery Revive

| Setting | Battery Saver | Battery Revive |
|---|---|---|
| Reduce Transparency | On | Off |
| Reduce Motion | On | Off |
| Reduce White Point | On | Off |
| Color Filters | On | Off |
| Always-On Display | Off | On |
| AirDrop | Off | Contacts Only |

Battery Revive sets these fixed values. It does not remember what you had before.

## App Settings

Run it while an app is open, for example from the Action button or Back Tap. It uses an unofficial `App-prefs` link, so it may not work with every app or iOS version.

## Koder

1. Asks what you want your code to do.
2. Lets you choose a language.
3. Sends the request to [Pollinations](https://pollinations.ai), a text generation service.
4. Shows the result and copies it to the clipboard.

**Setup question:** which languages to offer. Change the suggested list to the ones you use.

**Privacy:** your description is sent to Pollinations over the internet as part of a web address. Leave out passwords, keys and private code.

**Good to know:** Koder needs an internet connection and stops working if Pollinations is down or changes its service. Read generated code before you run it.

## Mindstorm

Copy something first, then run the shortcut and choose:

- **Link:** switches Safari to the tab group you picked and opens the copied link there.
- **Text:** adds a reminder called "Webpage" with the copied content in its URL field. It goes off when you arrive at the place you chose.

**Setup questions:** your Safari tab group, the place for the reminder and the Reminders list to use. Your answers stay in your own copy of the shortcut.

## Contributing

Ideas and fixes are welcome. Open an issue or a pull request.

## Author

Shrikar Nakhye · [Portfolio](https://itsshriks.github.io) · [LinkedIn](https://www.linkedin.com/in/itshriks/)
