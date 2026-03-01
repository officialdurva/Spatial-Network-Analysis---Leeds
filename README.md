# When Data Meets the City  
## Modeling Road Accidents & Urban Infrastructure in Leeds

Cities generate data every second — traffic flows, infrastructure usage, and unfortunately, road accidents.

This project explores a simple but focused question:

> **How do road accidents relate to the structure of the urban road network?**

Using UK road accident data (2017–2019) and OpenStreetMap infrastructure data, this notebook builds a geospatial workflow to analyze accident distribution in Leeds city centre and model the surrounding road network as a graph.

This project sits at the intersection of GIS, spatial data processing, and network representation.

---

## The Context

Urban planners and transport analysts often need to:

- Understand how incidents are distributed spatially  
- Examine infrastructure within defined study areas  
- Represent physical systems in analyzable formats  

To simulate this type of workflow, the analysis focuses on a **500m radius around Leeds city centre** and represents the road network as a graph structure.

---

## Project Scope

The notebook performs the following steps:

- Loads road accident CSV files for 2017, 2018, and 2019  
- Merges the datasets into a single DataFrame  
- Converts British National Grid coordinates (EPSG:27700) to WGS84 (EPSG:4326)  
- Creates geospatial objects using GeoPandas  
- Defines a 500m bounding box around Leeds city centre  
- Filters accident records within the defined spatial boundary  
- Extracts the road network from OpenStreetMap using OSMnx  
- Converts the road network into a NetworkX graph  
- Visualizes accident locations and the road network  

The notebook focuses on spatial data handling and network representation.

---

## Technical Workflow

### Data Loading and Merging

- Reads multiple annual CSV datasets  
- Combines them into a unified dataset  

### Coordinate Reference System (CRS) Transformation

- Uses `pyproj` to transform Easting/Northing (EPSG:27700)  
- Converts to Latitude/Longitude (EPSG:4326)  
- Creates geometries using `GeoPandas`  

### Spatial Filtering

- Defines a study area centred on Leeds city centre  
- Creates a 500m bounding box  
- Filters accident records within that boundary  

### Road Network Extraction

- Downloads street network data using OSMnx  
- Constructs a graph representation using NetworkX  
- Represents:
  - Intersections → Nodes  
  - Roads → Edges  

### Visualization

- Plots accident points  
- Plots the extracted road network  
- Displays spatial alignment between accidents and infrastructure  

---

## Conclusion

This project demonstrates:

- Multi-year dataset integration  
- Coordinate reference system transformation  
- Spatial filtering using bounding logic  
- OpenStreetMap data extraction  
- Graph representation of road infrastructure  
- Geospatial visualization in Python  

The result is a processed spatial dataset and a network model of the defined study area, suitable for further spatial or network-based analysis.

---
## Future Scope

Potential extensions to this work include:

- Applying network metrics to the constructed graph  
- Performing additional spatial analysis on accident distribution  
- Incorporating temporal breakdown of accident records  
- Expanding the study area beyond the 500m boundary  
- Packaging the workflow into modular Python scripts  
- Developing an interactive dashboard for exploration  

## Technologies Used

- Python  
- pandas  
- numpy  
- geopandas  
- shapely  
- pyproj  
- osmnx  
- networkx  
- matplotlib  
- folium  
- spaghetti (PySAL)  

---
