# Urban Tree Suitability – Vancouver, Canada

[Home](index.html) | [About](about.html) | [Resume](resume.html) | [Cholera](cholera.html) | [Urban Tree Suitability](urban-tree-suitability.html) | [Project 3](project3.html) | [Project 4](project4.html)

## Map: Urban Tree Suitability – Japantown

**Tools Used:** ArcGIS Online Map Viewer, Raster Functions, Clip Raster, Remap Raster, Create Buffers, Overlay Layers, Erase, and Summarize Within.

**Date Completed:** [August 2026]

![Urban tree suitability map showing potential planting areas, existing trees, street buffers, NDVI vegetation information, and dissemination areas in Vancouver's historic Japantown neighborhood.](urban-tree-suitability.png)

**Interactive Map:** [View the Urban Tree Suitability Map in ArcGIS Online](https://rccgis24.maps.arcgis.com/apps/mapviewer/index.html?webmap=99a400660ab74bdbbd1fb93e3daffe85&center=-123.091617%2C49.278758&scale=18055.9548215)

## The Question

The main question behind this project is where the City of Vancouver should prioritize planting additional urban trees. The project focuses on the historic Japantown neighborhood and uses an equity-based approach to identify areas that may need more tree coverage.

Urban trees provide shade, improve neighborhood environments, and can help reduce surface temperatures. However, tree canopy is not always distributed equally throughout a city. By examining vegetation, income, and surface temperature, city planners can identify neighborhoods that may benefit from additional public tree planting.

The goal of this analysis was to identify possible planting locations while considering existing trees and the amount of available space along streets.

## Data

I used several geographic data layers in ArcGIS Online to complete this project.

The main data layers included:

- **Vancouver NDVI:** Satellite vegetation information for Vancouver.
- **Japantown boundary:** Defines the study area and its dissemination areas.
- **Japantown trees:** Locations of existing street trees.
- **Japantown streets:** Street network used to identify potential planting areas.
- **JapantownNDVI:** NDVI raster clipped to the Japantown boundary.
- **JapantownRemap:** Reclassified raster separating vegetation from non-vegetation.
- **TreeBuffer:** Areas representing the existing tree crowns.
- **StreetsBuffer:** Areas within 10 meters of streets.
- **PlantingArea:** Potential planting space after existing tree crowns were removed.
- **DAPlantingArea:** Planting area summarized within the dissemination area boundaries.

The original datasets included dissemination area boundaries, Vancouver street tree data, and satellite imagery. The assignment identifies Statistics Canada, the City of Vancouver Open Data portal, and Copernicus as data providers.

## Method

I used ArcGIS Online analysis tools to identify potential planting locations in Japantown.

First, I clipped the Vancouver NDVI raster using the Japantown boundary. This removed the areas outside the study area so the analysis focused only on Japantown.

Next, I used the Remap Raster function to divide NDVI values into two classes. Values below 0.4 represented non-vegetation, while values from 0.4 to 1 represented vegetation.

I then created buffers around existing street trees using a crown-radius field. This allowed each tree to have a buffer based on its estimated crown size instead of giving every tree the same buffer distance.

After that, I created a 10-meter buffer around the street network to identify areas where street trees could potentially be planted. I used the Erase operation to remove areas already covered by existing tree crowns.

I added a Double field called SquareMeters and used the Arcade expression `AreaGeodetic($feature, 'square-meters')` to calculate the planting area in square meters.

Finally, I used Summarize Within to calculate the available planting area inside the Japantown dissemination area polygons.

The final result identified **91,369 square meters of potential planting space** within the study area's dissemination areas.

## A Design Choice I Made and Why

One important design choice was using different colored polygons to display the potential planting areas. This makes it easier to identify the areas where additional trees could be planted.

I also used the existing tree crown sizes instead of applying one standard buffer to every tree. This was important because trees have different crown sizes, and using the crown-radius field provided a more realistic estimate of the space already occupied by existing trees.

Another important choice was using a 10-meter buffer around streets. Since the project focuses on planting street trees, this helped limit the analysis to areas close to the road network instead of including land that would not be practical for street tree planting.

## A Limitation of This Map

One limitation is that the map identifies potential planting space but does not prove that every location is suitable for an actual tree. Some areas may have underground utilities, sidewalks, driveways, private property, or other obstacles that are not included in the analysis.

Another limitation is that the analysis focuses on available planting space and does not fully determine which individual locations should receive trees first. More information about property ownership, neighborhood needs, maintenance costs, and community priorities would be needed before making final decisions.

The project also demonstrates that geographic boundaries matter. The planting area was 161,844 square meters before being summarized within the Japantown boundaries. After restricting the results to the study area, the total was 91,369 square meters. This shows why it is important to use the correct geographic boundaries when comparing areas.

## What I Would Do Differently

If I were to improve this project, I would include more information about neighborhood income, surface temperature, and existing tree canopy when deciding which areas should receive priority.

I would also examine public property and underground utility information to determine which planting locations are actually available for city projects. This would help separate areas that appear suitable on the map from locations where the city could realistically plant trees.

Finally, I would improve the map legend and add a clearer explanation of the different colors and planting-area categories. I would also consider adding a ranking system to identify the neighborhoods with the greatest need for additional trees.

Overall, this project showed me how GIS can help cities make better decisions about public resources. It also demonstrated how spatial analysis can support more equitable urban forestry planning by identifying areas where additional tree coverage may be needed.

## Back to All Projects

[Return to the Portfolio Homepage](index.html)



Important details from your lab
