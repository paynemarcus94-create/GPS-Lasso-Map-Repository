# GPS Lasso Plus – Geographic Data Repository

## Overview

This repository is the central distribution platform for independently generated offline geographic data for GPS Lasso Plus.

Users will be able to independently select multiple geographic regions and choose which types of data they wish to install on their devices.

Regional data packages are intended to be generated, processed and verified using our dedicated GPS Lasso GeoData Builder system.

## Development Status

Currently under development and testing. No production-ready geographic data packages are available yet.

## GPS Lasso GeoData Builder

GPS Lasso GeoData Builder is an independent geographic data preparation and generation system being developed for GPS Lasso Plus.

Its planned responsibilities include:

- Obtaining raw geographic data from approved open-data sources.
- Generating regional offline visual maps.
- Generating regional road routing databases.
- Preparing regional Plus Code locality datasets.
- Managing shared geographic data across regional boundaries.
- Verifying file integrity and compatibility.
- Generating regional catalogue information.
- Preparing licensing and attribution documentation.
- Preparing verified geographic packages for publication.

The generation system is designed to reduce reliance on third-party prebuilt geographic packages and provide greater control over data compatibility, regional coverage and updates.

## Geographic Data Categories

### Offline Maps

Independently generated visual geographic maps for offline map rendering, journey displays and route visualization.

### Road Routing

Independently generated road network databases for offline road distance calculations, cross-border routing and configurable routing preferences.

### Plus Code Localities

Independently prepared geographic reference datasets for offline community identification and short Plus Code generation.

Each data category will support independent installation, updates and removal.

## Planned Regional Coverage

### Canada

- Alberta
- British Columbia
- Manitoba
- New Brunswick
- Newfoundland and Labrador
- Nova Scotia
- Northwest Territories
- Nunavut
- Ontario
- Prince Edward Island
- Quebec
- Saskatchewan
- Yukon

Alberta and Saskatchewan are the initial development and testing regions.

Additional countries and regions may be introduced in the future.

## Planned Features

- Automatic regional downloads
- Independent data category selection
- Multiple simultaneous region installations
- Offline map rendering
- Offline road routing
- Seamless cross-border routing
- Offline Plus Code locality recognition
- Independent regional data updates
- File integrity and compatibility verification
- Shared data files to reduce storage requirements
- Wi-Fi preferred downloads
- Optional mobile data downloads

Core GPS tracking will remain independent of downloadable geographic data.

## Regional Catalogue

The [Regional Catalogue](catalogue.json) provides the foundation for geographic data discovery, package availability, version management and shared file references.

Only verified and approved geographic packages will be advertised as available for download.

## Geographic Data Sources

Our intended geographic data sources include:

- [OpenStreetMap](https://www.openstreetmap.org/)
- [Natural Resources Canada](https://natural-resources.canada.ca/)
- Canadian Geographical Names Database (CGNDB)

Additional open-data sources may be incorporated following licensing, accuracy and compatibility verification.

## Geographic Data Generation Technologies

- [BRouter](https://github.com/abrensch/brouter)
- [Mapsforge](https://github.com/mapsforge/mapsforge)
- [Open Location Code (Plus Codes)](https://github.com/google/open-location-code)

These technologies are intended to support geographic data generation and offline functionality.

## Attribution and Licensing

Geographic data © OpenStreetMap contributors.

OpenStreetMap data is licensed under the Open Data Commons Open Database License (ODbL).

https://www.openstreetmap.org/copyright

Applicable Canadian government geographic datasets are subject to their respective open-data licences.

Independently generating geographic packages does not remove the licensing and attribution obligations of their underlying data sources.

See [Licensing and Attribution](LICENSING.md) for additional information.

## Privacy

This repository is intended exclusively for publicly distributable geographic data and supporting documentation.

GPS Lasso Plus application source code, GeoData Builder source code, private journey records, driver information and user credentials are not hosted here.

Geographic data processing, locality identification and road calculations within GPS Lasso Plus are intended to operate locally on the user's device.

## Disclaimer

Geographic data may contain inaccuracies or omissions. Road availability, surface conditions, community information and access restrictions may change.

## Project

**GPS Lasso Plus**

Offline GPS tracking, Plus Code location identification, mapping and road distance calculation.

**GPS Lasso GeoData Builder**

Independent geographic data generation, preparation and distribution.
