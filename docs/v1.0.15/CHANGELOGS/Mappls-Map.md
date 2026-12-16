## v8.3.5, 16 December 2026
- Implemented security enhancements

## v8.3.4, 03 November 2026
- Change parameter `searchType` to `global` in Autosuggest Request  
- Added `responseLang` in Poi Along the Route Request  
- Added `responseLang` in Text Search Request  
- Added `global` in Geocode Request 
- Change parmater `searchType` to `global` in Nearby Request  
- Change parameter `searchType` to `global` in Reverse Geocode Request 
- Added `linkId` in Directions Response  
- Updated DIGIPIN logic as per CEPT specifications dated 04 May 2026 
- Added parameters `directionsVisibility`, `stages`, `redTime`, `greenTime` in Route Report Summary Response 
- Added `height`, `length`, `weight` & `width` in Route Request for Trucking profile

## v8.3.3, 03 September 2026
- Updated minimum Android version to 23
- Fix Bitmap Optimisation Play Store Warning
- Bug Fixes and Improvement
- Implemented security enhancements

## v8.3.2, 01 July 2026
- Added `lang` parameter in Autosuggest & Nearby Response
- Added Reverse Geocode Nearby   
- Added `validIndication` in `IntersectionLanes` in Routing Response

## v8.3.1, 31 March 2026
- Remove `hyperLocal` & `zoom` from Autosugget Request.
- Remove `user` & `score` from Autosuggest Response.
- Added `searchType` in Autosuggest, Nearby & Reverse Geocode 
- Added `bounds`, `bridge` and `refLocation` in Poi Along Route Request 
- Added `suggestedSearchAtlas` in Poi Along Route Response  
- Added `actualGeoLevel` in Geocode Request
- Added `mapplsPinAdminType` in Geocode Response
- Remove `username`, `ignoreAutoExpand` & `includes` from Nearby Request
- Added `isVenue` & `venueDetails` in Reverse Geocode Response 
- Remove `username` from Text Search Request.
- Added `tollPass` and `eType` in Routing request. 
- Added `npToll` in Route Classes, `fromNodeIdx` and `toNodeIdx` in Leg Step & `consumption` in Annotation of Routing Response.  
- Fix request key `use_highways` from `use_highway` in Predective Route API

## v8.3.0, 01 September 2025
- Added 16 KB Support
- Updated minimum Android version to 21

## v8.2.9, 05 May 2025
- Added Ev Routing Api.
- Added Method to clear Map Cache 

## v8.2.8, 08 April 2025
- Implemented GPS priority in location settings to ensure location is obtained exclusively from GPS, disregarding network-based providers.
- Updated to latest DIGIPIN logic.

## v8.2.7, 03 February 2025
- Added `routeId` in Route Report Response
- Added `radioType` in Geolocation Api Request
- Added `accuracy` in Geolocation Api Response
- Added `filter` in Poi Along the Route Api Request
- Added `hourOfOperation`, `longDescription`, `shortDescription`, `richInfo` and `partnersFlag` in Poi Along the Route Api Response
- Revamped Smart Trip Planning Api
- Added `DigipinUtility` for getting DIGIPIN from Coordinates and vice versa
- Added Entry Coordinates in Reverse Geocode Response
- Added Internal Retry
- Bug Fixes and Security Enhancement

## v8.2.6, 14 November 2024
- Bug Fixes & Improvements

## v8.2.5, 10 October 2024
- Added EV Smart Trip Api

## v8.2.4, 09 September 2024
- Added 100 Coordinates Support in Distance Matrix Api

## v8.2.3, 24 July 2024
- Added Negative Latitude & Longitude Support in Autosuggest, Text Search and Nearby
- Bug Fixes & Improvements

## v8.2.2, 04 May 2024
- Added Census and LGD codes in `Geocode` and `Reverse Geocode`

## v8.2.1, 02 April 2024
- Bug Fixes & Improvements

## v8.2.0, 14 February 2024
- Added ApiResponse for Background api calls to get the Response code of failure
- Bug Fixes & Improvements

## v8.1.3, 04 February 2024
- Bug Fixes & Improvements

## v8.1.2, 28 December 2023
- Bug Fixes & Improvements

## v8.1.1, 21 November 2023
- Added `PageInfo` in POI Along Route Response.
- Bug Fixes & Improvements

## v8.1.0, 30 October 2023
- Security Improvements. 

## v8.0.9, 30 June, 2023
- Added `getCoordinates()` in DirectionRoute.
- Bug Fixes & Improvements

## v8.0.8, 02 June, 2023
- Added Location play service v21.0.1 Support.
- Bug Fixes & Improvements

## v8.0.7, 02 May, 2023
- Added Predictive Routing APIs
- Bug Fixes & Improvements

## v8.0.6, 03 April, 2023
- Added Geolocation API
- Added `routeIndex` request parameter in Trip Cost Estimation API.
- Added `lang` request parameter  in Reverse Geocode API.
- Bug Fixes & Improvements

## v8.0.5, 06 February, 2023
- Added Error Codes while initialising the map
- Added Reset Compass Engine
- Bug Fixes & Improvements

## v8.0.4, 18 October, 2022
- Added PlaceClickListener on map which provides `mapplsPin`
- Bug Fixes & Improvements

## v8.0.3, 26 September, 2022
- Added Weather API

## v8.0.2, 28 August, 2022
- Added Android auto support

## v8.0.1, 19 August, 2022
- Added `mapplsPin` in Reverse Geocode
- Bug Fixes

## v8.0.0, 14 June, 2022
- Initial Mappls Release