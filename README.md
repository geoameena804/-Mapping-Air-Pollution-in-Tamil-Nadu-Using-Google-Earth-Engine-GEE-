# -Mapping-Air-Pollution-in-Tamil-Nadu-Using-Google-Earth-Engine-GEE-
🛰️ This project demonstrates how remote sensing and geospatial technology can support urban environmental analysis and decision-making for air quality management.

/**** Start of imports. If edited, may not auto-convert in the playground. ****/
var AOI = ee.FeatureCollection("projects/ee-ameenarazi0919/assets/TAMILNADU_STATE_BDY");
/***** End of imports. If edited, may not auto-convert in the playground. *****/

// Define Date Range
var startDate = '2023-01-01';
var endDate = '2023-12-31';

// Load Landsat 9 TOA Image Collection
var landsat9 = ee.ImageCollection("LANDSAT/LC09/C02/T1_TOA")
  .filterBounds(AOI)
  .filterDate(startDate, endDate)
  .filterMetadata('CLOUD_COVER', 'less_than', 10);

// Function to compute NDVI
var calcNDVI = function(image) {
  var ndvi = image.normalizedDifference(['B5', 'B4']).rename('NDVI');
  return ndvi.copyProperties(image, ['system:time_start']);
};

// Apply NDVI calculation to the image collection
var ndviCollection = landsat9.map(calcNDVI);

// Create a list of months
var months = ee.List.sequence(1, 12);

// Compute mean NDVI for each month
var monthlyNDVI = ee.ImageCollection(
  months.map(function(m) {
    m = ee.Number(m);
    var filtered = ndviCollection.filter(ee.Filter.calendarRange(m, m, 'month'));
    var mean = filtered.mean().set({
      'month': m,
      'system:time_start': ee.Date.fromYMD(2023, m, 1).millis()
    });
    return mean;
  })
);

// Visualization parameters
var ndviParams = {min: -1, max: 1, palette: ['yellow', 'green', 'red']};

// Center and add median NDVI to the map
Map.centerObject(AOI, 9);
Map.addLayer(monthlyNDVI.median().clip(AOI), ndviParams, 'Median NDVI 2023');

var chart = ui.Chart.image.series({
  imageCollection: monthlyNDVI,
  region: AOI,
  reducer: ee.Reducer.mean(),
  scale: 250,  // coarser resolution reduces number of pixels
  xProperty: 'system:time_start'
}).setOptions({
  title: 'Monthly NDVI Time Series (2023)',
  vAxis: {title: 'NDVI'},
  hAxis: {title: 'Date'},
  lineWidth: 2,
  pointSize: 4
});
print(chart);



// Export all 12 NDVI bands as a single image (1 band per month)
Export.image.toDrive({
  image: monthlyNDVI.toBands().clip(AOI),
  description: 'Monthly_NDVI_2023',
  folder: 'GEE_Exports', // Optional: name of your Google Drive folder
  fileNamePrefix: 'NDVI_2023',
  scale: 30,
  region: AOI,
  maxPixels: 1e13
});
