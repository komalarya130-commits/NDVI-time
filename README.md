# NDVI Time Series Analysis using Google Earth Engine

## Project Overview

This project demonstrates how to analyze vegetation health over time using **NDVI (Normalized Difference Vegetation Index)** in Google Earth Engine (GEE).

The goal is to monitor crop growth, detect stress, and understand seasonal vegetation patterns using satellite data.

---

##  Data Source

* Sentinel-2 Surface Reflectance (COPERNICUS/S2_SR)
* Time Period: 2022–2023
* Cloud Filter: < 20%

---

## Study Area

A farm location (point-based analysis) is used to extract NDVI values over time.

---

##  Methodology

### 1. Define Farm Location

A geographic point representing the farm area is selected.

### 2. Load Satellite Data

Sentinel-2 image collection filtered by:

* Location
* Date range
* Cloud cover

### 3. NDVI Calculation

NDVI is computed using:
NDVI = (NIR - RED) / (NIR + RED)

Where:

* NIR = Band 8
* RED = Band 4

### 4. Time Series Analysis

A time-series chart is created using:
ui.Chart.image.series()

This plots NDVI values over time for the selected farm point.

---

##  Code Snippet

```javascript
var farmPoint = ee.Geometry.Point([longitude, latitude]);

var collection = ee.ImageCollection('COPERNICUS/S2_SR')
  .filterBounds(farmPoint)
  .filterDate('2022-01-01', '2023-01-01')
  .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', 20));

var addNDVI = function(image) {
  var ndvi = image.normalizedDifference(['B8', 'B4']).rename('NDVI');
  return image.addBands(ndvi);
};

var ndviCollection = collection.map(addNDVI).select('NDVI');

var chart = ui.Chart.image.series({
  imageCollection: ndviCollection,
  region: farmPoint,
  reducer: ee.Reducer.mean(),
  scale: 10,
  xProperty: 'system:time_start'
});

print(chart);
```

---

##  Output

* NDVI Time Series Chart (Vegetation trends over time)
* CSV file of NDVI values
* NDVI Map (PNG)
* LULC Classification Map (optional)

---

##  Project Files

* `README.md` → Project documentation
* `ndvi_timeseries.csv` → Exported NDVI data
* `ndvi_map.png` → NDVI visualization
* `lulc_map.png` → Land Use/Land Cover classification

---

## Applications

* Crop health monitoring 
* Drought detection 
* Seasonal vegetation analysis 
* Precision agriculture 

---

##  Challenges

* Cloud contamination affects NDVI
* Single-point analysis may miss spatial variation
* Requires preprocessing for accurate results

---

##  Future Scope

* Multi-point or field-level NDVI analysis
* Integration with machine learning models
* Automated crop stress detection
* Monthly NDVI smoothing

---

## Acknowledgment

This project is built using Google Earth Engine and Sentinel-2 satellite data.

---

##  Contact

Feel free to connect for collaboration or freelance GIS/Remote Sensing work.
