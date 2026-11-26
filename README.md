# GPS Lasso Plus – Geographic Data Repository

## Overview

This repository is the central distribution platform for independently generated geographic data for GPS Lasso Plus.

Users will be able to independently select multiple geographic regions and choose which types of data they wish to install or access on their devices.

Geographic packages are generated, processed and verified using our dedicated GPS Lasso GeoData Builder system.

## Development Status

Currently under development and testing. No production-ready geographic data packages are publicly available yet.

## GPS Lasso GeoData Builder

GPS Lasso GeoData Builder is an independent geographic data preparation and generation system developed for GPS Lasso Plus.

Its current and planned responsibilities include:

- Obtaining raw geographic data from approved open-data sources.
- Generating regional offline visual maps.
- Generating regional road routing databases.
- Preparing regional Plus Code locality datasets.
- Generating satellite imagery archives.
- Managing shared geographic data across regional boundaries.
- Automated processing queues.
- Independent background processing.
- Processing checkpoint recovery.
- Configurable processing performance.
- File integrity and compatibility verification.
- Generating regional catalogue information.
- Preparing licensing and attribution documentation.
- Preparing verified geographic packages for publication.

## Geographic Data Categories

### Offline Maps

Independently generated visual geographic maps for offline map rendering, journey displays and route visualization.

### Road Routing

Independently generated road network databases for offline road distance calculations, cross-border routing and configurable routing preferences.

### Plus Code Localities

Independently prepared geographic reference datasets for offline community identification and short Plus Code generation.

### Satellite Imagery

Independently processed natural-colour satellite imagery intended for on-demand streaming.

Initial satellite coverage is planned using Copernicus Sentinel-2 imagery at a native resolution of approximately 10 metres per pixel.

Satellite imagery functionality is intended to support:

- On-demand imagery downloads.
- Multiple map zoom levels.
- Local imagery caching.
- Configurable cache storage limits.
- Saving selected areas for offline viewing.
- Wi-Fi and mobile data controls.
- Automatic fallback to conventional offline maps when imagery is unavailable.

High-resolution aerial photography may be introduced in future releases following licensing and technical verification.

## Map Viewing Modes

GPS Lasso Plus is intended to support three independent map viewing modes:

- Standard – Conventional offline geographic maps.
- Satellite – Natural-colour satellite imagery.
- Hybrid – Satellite imagery with geographic labels, roads and journey overlays.

Core GPS tracking, road routing and locality identification will remain independent of satellite imagery availability.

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

- Automatic regional downloads.
- Independent data category selection.
- Multiple simultaneous region installations.
- Offline map rendering.
- Offline road routing.
- Seamless cross-border routing.
- Offline Plus Code locality recognition.
- On-demand satellite imagery.
- Local satellite imagery caching.
- Independent regional data updates.
- File integrity and compatibility verification.
- Shared data files to reduce storage requirements.
- Wi-Fi preferred downloads.
- Optional mobile data downloads.

Core GPS tracking will remain independent of downloadable geographic data and internet connectivity.

## Regional Catalogue

The [Regional Catalogue](catalogue.json) provides the foundation for geographic data discovery, package availability, version management and shared file references.

Only verified and approved geographic packages will be advertised as available.

## Geographic Data Sources

Current and intended geographic data sources include:

- [OpenStreetMap](https://www.openstreetmap.org/)
- [Natural Resources Canada](https://natural-resources.canada.ca/)
- Canadian Geographical Names Database (CGNDB)
- [Copernicus Sentinel-2](https://dataspace.copernicus.eu/)

Additional open-data sources may be incorporated following licensing, accuracy and compatibility verification.

## Geographic Data Generation Technologies

Current and proposed technologies include:

- [BRouter](https://github.com/abrensch/brouter)
- [Mapsforge](https://github.com/mapsforge/mapsforge)
- [Open Location Code (Plus Codes)](https://github.com/google/open-location-code)
- [GDAL](https://gdal.org/)
- [PMTiles](https://github.com/protomaps/PMTiles)

These technologies support or are being evaluated for geographic data generation, distribution and offline functionality.

## Attribution and Licensing

Geographic data © OpenStreetMap contributors.

OpenStreetMap data is licensed under the Open Data Commons Open Database License (ODbL).

https://www.openstreetmap.org/copyright

Applicable Canadian government geographic datasets are subject to their respective open-data licences.

Satellite imagery derived from Copernicus Sentinel data will be subject to applicable Copernicus data licensing and attribution requirements.

Independently generating geographic packages does not remove the licensing and attribution obligations of their underlying data sources.

See [Licensing and Attribution](LICENSING.md) for additional information.

## Privacy

This repository is intended exclusively for publicly distributable geographic data and supporting documentation.

GPS Lasso Plus application source code, GeoData Builder source code, private journey records, driver information and user credentials are not hosted here.

Core GPS tracking, locality identification and road calculations are intended to operate locally on the user's device.

Optional on-demand satellite imagery requests may reveal the approximate geographic area being viewed to the imagery hosting provider.

## Disclaimer

Geographic data may contain inaccuracies or omissions. Road availability, surface conditions, community information and access restrictions may change.

Satellite imagery is not live and may not reflect current ground conditions.

## Project

**GPS Lasso Plus**

Offline GPS tracking, Plus Code location identification, geographic mapping, satellite imagery and road distance calculation.

**GPS Lasso GeoData Builder**

Independent geographic data generation, preparation, verification and distribution.
