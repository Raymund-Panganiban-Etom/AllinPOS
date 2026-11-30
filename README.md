# AllinPOS

AllinPOS is an offline-first Android POS project built with Kotlin, Jetpack Compose, Room, and Gradle Kotlin DSL. This repository currently contains a functional starter/prototype, not a complete production POS.

## Requirements

- JDK 17 or newer
- Android SDK with API 35 installed

## Build and test

On Windows, from this directory:

```powershell
.\gradlew.bat assembleDebug
.\gradlew.bat testDebugUnitTest
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

## Current implementation

- Compose POS, inventory/demo-data, reports, and settings screens
- Room-backed local catalog and sales, stock decrement during checkout, sequential invoice numbers, and lifetime sales total
- Tax calculator for VAT-inclusive prices, exempt/zero-rated items, and eligible statutory discounts
- ESC/POS receipt formatter with 58mm/80mm column presets and optional paper cut
- Printer transports for Bluetooth Classic, USB, and TCP/IP
- Unit tests covering the tax calculations

## Not yet implemented

The project is incomplete relative to the full product requirements. In particular, it does not yet include a camera barcode-scanning flow, product editing or variants, restaurant/service-specific checkout workflows, split bills or KOT, void/refund and manager authorization flows, X-Readings, analytics/CSV export, a receipt branding editor or digital receipt sharing, or printer discovery and runtime permission flows. The printer transports and tax/receipt output have not been validated against physical devices or certified for regulatory use.

Do not treat generated receipts as proof of BIR compliance. Confirm applicable requirements and obtain the necessary approvals and certification before operational use.
