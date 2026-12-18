# STOCKMASTER — Android shop management

STOCKMASTER is an offline-first Android application project for a Kenyan general retail shop (duka). Currency is KSh. It uses Kotlin, Jetpack Compose and a Room/SQLite database stored on the device.

## Implemented in this source project

- Native Android application shell with a white-and-green Material 3 interface.
- Persistent local product catalogue with unique SKU, category, buying price, selling price, quantity and low-stock threshold.
- Stock receiving and stock movement records.
- Point-of-sale transaction for a selected product, including quantity validation, payment method and customer name.
- Sale headers and sale lines preserve the sale-time selling price and cost; stock reduction and sale creation run in a Room transaction.
- Expense records.
- Customer and supplier registers.
- Customer credit records and repayment entries.
- Profit calculator for unit and batch calculations, extra costs, profit/loss, per-unit profit, margin, markup and break-even selling price.
- Sales, cost of goods, expenses and estimated net-profit summaries.

## Build with Android Studio

1. Install Android Studio on a desktop/laptop and install Android SDK Platform 35.
2. Open this `STOCKMASTER` folder in Android Studio.
3. Allow Gradle to sync and download the declared dependencies.
4. Connect an Android phone with USB debugging enabled, or create an emulator.
5. Select the `app` run configuration and press **Run**.
6. For an APK, choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

The project uses Android Gradle Plugin 8.7.3, Kotlin 2.0.21, Compose BOM 2024.12.01 and Room 2.6.1. It has not been compiled or device-tested in this environment because an Android SDK/Gradle build installation is not available here. Therefore this archive is source code, not an installable APK, and a successful build must be verified in Android Studio.

## Data and privacy

- Business records are stored in the app's private local Room database (`stockmaster_local.db`). No server or cloud account is required.
- Android app-private storage is removed when the app is uninstalled or its data is cleared. This version does not yet include an in-app encrypted backup/restore workflow. Export and verify a backup feature before relying on this app for sole business records.
- No payment gateway, M-Pesa API, receipt printer, barcode scanner, multi-user sync, employee permissions, PIN lock, database encryption, PDF export, or automated tax/eTIMS integration is included in this version.

## Important accounting scope

The sale record stores cost of goods using the product's current recorded buying price at the moment the sale is recorded. For accurate inventory valuation where purchase prices change, a future purchase-batch / weighted-average or FIFO costing workflow is required. The displayed net profit is an estimate based on sales, cost of goods and expenses entered into the app; it is not audited accounting output.

## Before production release

- Build and test on supported Android phones (including low-memory devices).
- Add encrypted export/import backup and test restore.
- Add purchase invoices / supplier stock receiving and robust historical inventory costing.
- Add multi-item cart, discounts, returns/refunds, voids and receipt/PDF printing.
- Add app PIN/biometric lock, database encryption, audit trail and employee roles.
- Add customer debt allocation and repayment limits/validation.
- Add automated unit/UI tests, accessibility checks, crash handling and database migration tests.
- Review Kenya data protection, tax and eTIMS obligations for the intended use before commercial release.
- Prepare signed release build, privacy policy, store listing and Google Play compliance review.

## Build APK using GitHub Actions (possible from a phone)

The repository includes `.github/workflows/android-build.yml`. After uploading this project to a GitHub repository, open the repository's **Actions** tab and run **Build STOCKMASTER APK** (or push to `main`). If the workflow succeeds, download the `STOCKMASTER-debug-apk` artifact from that workflow run. This produces a debug APK for testing, not a signed production release. Review the code and test the APK before entering real business records.
