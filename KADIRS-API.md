# KADIRS Change Log
 All notable changes to this project will be documented in this file
## [2.1.0-rc] - 12/10/2021
This is not the very first release. This is however the very first release after creation of this page
### Added
1. Added New version of `get customer` which allows debit processing
1. Debt processing in transaction
### Changed
1. `sync/transactions` endpoint will now accept `plateNumber` as a parameter
2. `sync/transactions` endpoint will now accept `itemID` as a value of `0` for debt payment
### Fixed
1. PlateNumber inconsistencies
## [2.2.0-rc] - 12/10/2021

### Added
1. Added `debt` to `registered-customer/` route
### Changed

### Fixed
1. debt calculator library