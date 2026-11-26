# GPS Lasso Plus – Licensing and Attribution

## 1. Independent Geographic Data Generation

Geographic packages distributed through this repository are independently generated or prepared using GPS Lasso GeoData Builder.

GPS Lasso GeoData Builder processes approved geographic source datasets into regional maps, road routing databases, locality reference files and satellite imagery archives.

Independent generation does not constitute ownership of the underlying geographic data or remove its original licensing obligations.

All applicable source-data licences, attribution requirements and redistribution conditions must be respected.

## 2. OpenStreetMap Geographic Data

© OpenStreetMap contributors.

OpenStreetMap data is available under the Open Data Commons Open Database License (ODbL) version 1.0.

- Copyright and attribution: https://www.openstreetmap.org/copyright
- Licence: https://opendatacommons.org/licenses/odbl/1-0/
- Attribution guidelines: https://osmfoundation.org/wiki/Licence/Attribution_Guidelines

Regional visual maps and road routing databases generated from OpenStreetMap data remain subject to applicable ODbL requirements.

Applicable database share-alike, attribution and source-access requirements will be satisfied when publishing derived geographic databases.

## 3. Canadian Government Geographic Data

Canadian geographic locality datasets are prepared using official government data, including the Canadian Geographical Names Database (CGNDB).

Data provider: Natural Resources Canada.

Where applicable, these datasets are licensed under the Open Government Licence – Canada.

- Natural Resources Canada: https://natural-resources.canada.ca/
- Open Government Licence – Canada: https://open.canada.ca/en/open-government-licence-canada

Each published dataset will include its applicable source information, attribution and licence notice.

Dataset-specific licensing requirements must be verified before publication.

## 4. Offline Visual Map Generation

Generation technology: Mapsforge.

Mapsforge provides open-source tools and libraries for generating and rendering offline geographic maps.

The Mapsforge software library is licensed under LGPL version 3, with additional exceptions specified by the Mapsforge project.

- Project: https://github.com/mapsforge/mapsforge
- Licence information: https://github.com/mapsforge/mapsforge#license

Regional visual maps are generated directly from approved raw geographic data.

Generated map files remain subject to the applicable licences of their underlying geographic datasets.

Applicable software licensing obligations will be addressed wherever Mapsforge software or libraries are distributed.

## 5. Offline Road Routing Generation

Generation technology: BRouter.

BRouter provides open-source tools for generating offline road routing databases and performing route calculations.

The BRouter software is licensed under the MIT License.

- Project: https://github.com/abrensch/brouter
- Licence: https://github.com/abrensch/brouter/blob/master/LICENSE

Regional routing files are generated directly from approved raw geographic data.

Restricted third-party elevation datasets will not be incorporated unless their applicable commercial use and redistribution permissions have been established.

Initial routing packages are generated without restricted elevation data.

Generated routing databases remain subject to applicable geographic source-data licences.

## 6. Plus Code Locality Data

Locality datasets provide geographic reference information for offline community identification and short Plus Code generation.

Locality packages are independently prepared from approved geographic names datasets.

Plus Code technology is based on the Open Location Code project.

- Project: https://github.com/google/open-location-code
- Software licence: Apache License 2.0

The licences governing Open Location Code software and the underlying geographic locality datasets are separate.

All applicable geographic data attribution and redistribution requirements must be preserved.

## 7. Satellite Imagery

Initial satellite imagery coverage is intended to use Copernicus Sentinel-2 geographic observation data.

Copernicus Sentinel data is available under a free, full and open data policy that permits lawful commercial use, processing, modification and redistribution, subject to its applicable legal notice.

- Copernicus Data Space Ecosystem: https://dataspace.copernicus.eu/
- Copernicus Sentinel data licence: https://ewds.climate.copernicus.eu/licences/ec-sentinel
- Terms and conditions: https://dataspace.copernicus.eu/terms-and-conditions

Satellite imagery packages are intended to be independently processed from approved source imagery.

Initial processing is intended to include natural-colour imagery, cloud filtering, geographic mosaicking, compression and multiple map zoom levels.

### Required Attribution

Unmodified Sentinel data:

Copernicus Sentinel data [Year]

Modified or processed Sentinel data:

Contains modified Copernicus Sentinel data [Year]

The applicable source imagery year or years will be included in published package documentation and imagery attribution.

Attribution will also be displayed within GPS Lasso Plus when applicable satellite imagery is presented.

### Imagery Distribution

Satellite imagery is intended to support:

- On-demand streaming.
- Local device caching.
- Selected-area offline storage.
- Independent imagery updates.

All imagery distribution and caching must comply with applicable source-data licences and hosting-provider terms.

Public availability of imagery does not automatically establish permission for commercial redistribution.

Third-party imagery with unresolved licensing restrictions will not be incorporated into public releases.

### Imagery Limitations

Satellite imagery is not live.

Imagery may contain clouds, seasonal differences, outdated geographic features or processing artifacts.

The initial target native resolution is approximately 10 metres per pixel. Enlarging imagery does not increase its native geographic detail.

## 8. Satellite Imagery Generation Technologies

Proposed technologies include:

- GDAL: https://gdal.org/
- PMTiles: https://github.com/protomaps/PMTiles

These technologies are being evaluated for geographic imagery processing, compression, indexed archive generation and on-demand delivery.

Applicable software licences and third-party dependency obligations will be verified before distribution.

## 9. Source Data Verification

Before geographic source data is incorporated into a published package, its applicable permissions must be reviewed for:

- Commercial use.
- Modification and processing.
- Redistribution.
- Attribution.
- Database share-alike requirements.
- Source-access requirements.
- Additional third-party restrictions.

Data with unresolved licensing or redistribution restrictions will not be included in approved public releases.

## 10. Regional Data Package Documentation

Each published regional package must include or reference:

- Original geographic data sources.
- Applicable data licences.
- Required attribution.
- Source dataset publication or acquisition date.
- Package generation date.
- Package version.
- Generation tool versions.
- Geographic coverage.
- File integrity checksums.
- Applicable source-access information.
- Additional third-party notices.

Satellite imagery packages must additionally document applicable imagery acquisition dates, native resolution, available zoom levels and processing methods.

Generation records and configurations will be maintained to support reproducibility and future updates.

## 11. GPS Lasso Plus and GeoData Builder

The licences applicable to geographic data and third-party software do not automatically apply to independently developed GPS Lasso Plus or GPS Lasso GeoData Builder source code.

Neither application's source code is distributed through this repository.

Applicable third-party software licensing obligations will be respected separately.

## 12. Publication Status

This repository is currently under development.

Geographic packages will only be published after their source-data licensing, redistribution permissions, generation results, file integrity and technical compatibility have been reviewed.

Satellite imagery hosting and on-demand delivery remain subject to technical verification and hosting-provider approval.
