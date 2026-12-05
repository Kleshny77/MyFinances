# MyFinances

[Русский](README.md) · **English**

An iOS personal finance app for recording income and expenses, tracking account balances, and seeing which categories account for the most spending.

A coursework project for the Yandex School of Mobile Development.

## What you can do

- Add or edit a transaction and specify its category, date, and comment.
- See the account balance and the income and expense history for a selected period.
- Compare categories and their shares on a chart.
- Find a category by name.

## Project architecture

- **SwiftUI and UIKit.** The [app scenes](MyFinances/Scenes) use SwiftUI, and the transaction analysis screen also uses UIKit. The local [Utilities](https://github.com/Kleshny77/Utilities) package provides the pie chart.
- **Data.** The [services](MyFinances/Services) use a coursework REST API and a local SwiftData store. The local model queues transactions for retry.
- **Tests.** [MyFinancesTests](MyFinancesTests) covers transaction data transformations and parsing.

## Open in Xcode

You need Xcode with an iOS 18.4 or later simulator. Clone the app and package into the same parent directory.

```bash
git clone https://github.com/Kleshny77/MyFinances.git
git clone https://github.com/Kleshny77/Utilities.git
open MyFinances/MyFinances.xcodeproj
```

Keep the directory name `Utilities`. The app uses the package at `../Utilities`. Choose the **MyFinances** scheme and run it in iPhone Simulator. Server-backed flows require active access to the coursework API. To see the interface with demonstration data, open the SwiftUI preview for the [expense row](MyFinances/UIComponents%20/Cells/TransactionsListOutcomeCellView.swift).
