# Release 2

- Modernized UI
- New Statistics Page that tracks Golden and Sources size evolution over time
- New Address Search feature that allows free form searching leveraging greycat text_search + postal libraries
- Migrated from greycat version 7 to 8 

# Release 1.4

## Added

- **Wiki Integration**: Added a direct link to the Golden Record Quality Wiki on the Quality Dashboard page.
- **Full Address Search**: Add a search bar directly on the map interface.
- Display source-specific colored pins on the Golden Records map.
- **UI & Navigation Improvements**: Add a direct source link next to each data card in the UI.
- Add commune filtering to reconciliation page.
- Create a dedicated Address Reconciliation API to get a golden record and its linked records from a free form address.
- Periodically update CACLR And BDA records and semi automate new golden address creation and linking.
- Deprecate Source records if they are not contained in the most recent automatic updates.
- Add a satellite view layer choice across all maps.
- Allow batch linking of unlinked records based on their overall Score.

## Changed

- **Rating System Overhaul**: Replaced the previous star rating system with more precise percentage-based ratings.
- **Dashboard Rebranding**: Renamed the "Quality History" view to "Quality Dashboard" to better reflect its function.
- **Field Name Standardization**: Renamed the 'city' and 'municipality' data fields to 'locality' and 'Commune' respectively.

# Release 1.3

## Added

- **App Versioning**: Integrated the application version display in the frontend, including a direct link to the changelog.
- **API Documentation Access**: Added a direct link to the API documentation within the frontend interface.
- **GeoJSON Support**: Implemented GeoJSON export/format support for Golden Records.
- **Match Quality Monitoring**: New view to monitor and track the overall quality of record matching.
- **Enhanced Reconcile View**: Added the ability to see all details of individual records within the reconcile interface.
- **Flexible Golden Records**: Added the possibility to link to any existing golden record.
- **Distance-Based Scoring**: Integrated distance metrics into the reconciliation scoring logic.

## Fixed

- **Golden Record Visibility**: Resolved an issue where records promoted to "golden record" status were not being displayed.

## Documentation

- **Matching Logic**: Completed technical documentation for the system's matching logic.

# Release 1.2 Completed

### Added

- **Search by Geoportal ID**: Implemented the ability to search records using Geoportal identifiers.
- **Golden Record API**: New API endpoint to retrieve all golden records.
- **Full Record Promotion**: Capability to promote an entire record to "Golden" status.
- **Quality Indicators**: Added quality indicators for Golden Records.
- **Traffic Tracking**: Implemented recording and tracking for system traffic.
- **Source Attribute Visibility**: Display of all attributes on the Sources panels.
- **Map Visuals**: Markers on the main map now utilize Source and Layer data for better distinction.
- **Infrastructure**: Deployed automated backup mechanisms.

### Fixed

- **OSM Reconciliation**: Fixed broken reconciliation logic for OpenStreetMap data.
- **Geoportail API**: Corrected a typo in the Geoportail search API name.
- **CACLR Validity**: Fixed the "Start validity date" logic on CACLR records.

### Documentation

- **OpenAPI**: Cleaned up and finalized the OpenAPI/Swagger documentation.

# Release 1.1