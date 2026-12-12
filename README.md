# Project 3: Building Detection with AI - Resende, RJ, Brazil

## Overview
Automatic building footprint detection using Artificial Intelligence (Mapflow AI) 
on high-resolution satellite imagery, mapped and validated in QGIS.

**Study Area:** Downtown Resende, RJ, Brazil (near Resende Shopping)
**Area of Interest (AOI):** 0.03 km²

![Map](map_building_detection_resende.png)

[View on Google Maps](https://maps.app.goo.gl/2kKm49GG1TGA)

## Tools
- Mapflow AI (AI Building Detection Model)
- QGIS 3.40.8
- Mapbox Satellite / Google Hybrid Imagery
- GeoJSON

## Methodology
1. Defined an Area of Interest (AOI) of 0.03 km² in downtown Resende, RJ
2. Ran Mapflow AI Building Detection model on satellite imagery
3. Exported results as GeoJSON
4. Imported to QGIS, validated topology and calculated area
5. Produced final cartographic layout with graticule in Degrees, Minutes, Seconds (DMS)

## Results
- **Buildings detected:** 40
- **Total built area:** 15,440 m²
- **AOI:** 0.03 km²
- **Detection:** Automatic segmentation by AI, with visual validation

## Files
- `map_building_detection_resende.png` - Final map
- `resende_buildings.geojson` - Building footprints detected by AI
- `aoi_resende.geojson` - Area of Interest

## Key Insights
- AI correctly detected complex rooftops, including Resende Shopping and surrounding commercial buildings
- Buildings outside the AOI were intentionally not processed, to keep the test controlled
- The method is scalable for urban planning, cadastre updating, and territorial analysis

## Author
**Renato Dantas** - Geoprocessing & Remote Sensing
