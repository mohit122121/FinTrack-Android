# Ledger for Android (phases 1 and 2)
Build status: NOT compiled or tested.

## Build
- GitHub: put the CONTENTS of this folder (including .github) at the repository root, then Actions > Build APK > Run workflow. Download the ledger-debug-apk artifact.
- Android Studio (JDK 17): open the folder, sync, Build > Build APK(s).

## Written
Transaction add/view/edit/delete, search and filters, dashboard, banks, beneficiaries, favourites, modes, categories, drawer, Hilt, Room with 1-to-2 migration, unit tests.

## Remaining
- Transactions hold bank and beneficiary IDs (no SQL foreign keys); renames update old records. Beneficiaries still link to banks by name. Older records are not linked to beneficiaries.
- No instrumented database, migration or UI tests.
- Phases 3 to 5.
