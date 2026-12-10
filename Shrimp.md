[Home](index.html) | [About](about.html) | [Resume](resume.html) | [Cholera](Cholera.html) | [Shrimp](Shrimp.html) | [Covid 19](Covid19.html) | [Redlining](Redlining.html)

 
# Sustainable Shrimp Farm Site Suitability – Gulf of Nicoya, Costa Rica


## Map: Sustainable Shrimp Farm Site Suitability

**Tools Used:** ArcGIS Pro, Spatial Analyst, Reclassify, Raster Calculator, and Locate Regions.

**Date Completed:** [October 2026]

<img width="1650" height="1275" alt="Shrimp" src="https://github.com/user-attachments/assets/234fb028-797a-402e-ad0f-796f329f3769" />


## The Question

The main question behind this project is where new sustainable organic shrimp farms could be located in the Gulf of Nicoya in Costa Rica. Shrimp farming can create environmental problems when farms are built in mangrove forests or use intensive farming practices that damage nearby ecosystems.

The goal of this project was to identify locations that would support shrimp farming while reducing environmental impacts. I used GIS suitability analysis to compare land cover, distance to salt water, distance to rivers, distance to roads, and slope.

The project also focused on avoiding mangrove forests and built-up areas. By combining these factors, I could identify locations that were more suitable for sustainable shrimp farming.

## Data

I used several geographic datasets in ArcGIS Pro to build the suitability model.

The main data layers included:

- **Land_Cover:** Land cover categories such as rangeland, crops, trees, flooded vegetation, bare ground, built areas, water, and mangroves.
- **Dist_Saline_Water:** Distance from each raster cell to the Gulf of Nicoya.
- **Dist_Rivers:** Distance from each cell to the nearest river.
- **Dist_Roads:** Distance from each cell to the nearest road.
- **Slope:** Terrain steepness, measured in degrees.
- **Hillshade:** Terrain visualization used as a background reference.
- **Gulf_Water:** Shows the saltwater area of the Gulf of Nicoya.

The road and river data came from OpenStreetMap through GeoFabrik. The land-cover raster was based on the ArcGIS Living Atlas Sentinel-2 10-meter Land Use/Land Cover data for 2023, with additional information from OpenStreetMap. The slope and hillshade data came from the ArcGIS Living Atlas Terrain image service.

## Method

I created a weighted suitability model using the Reclassify and Raster Calculator tools in ArcGIS Pro.

First, I examined the five criteria layers to understand how land cover, water, roads, rivers, and slope affected possible farm locations.

Next, I used Reclassify to assign each criterion a score from 1 to 10. A score of 10 represented the most suitable conditions, while a score of 1 represented the least suitable conditions.

The distance to salt water received the highest scores for locations within 1,000 meters of the gulf. Areas farther away received lower scores. I also gave higher scores to locations close to rivers and roads because farms need water access and transportation to move shrimp to market.

For slope, flat areas received the highest scores because shrimp ponds need relatively level ground. Land cover was also reclassified. Rangeland received a score of 9, crops received 6, and mangroves and built areas were assigned NODATA so they would be excluded from the final analysis.

After reclassifying the five criteria, I used Raster Calculator to combine them with different weights. The exact equation was:

    4 * "RC_Saline_Water" + 3 * "RC_Rivers" + 2 * "RC_Slope" + "RC_Land_Cover" + "RC_Roads"

Salt water received the greatest weight because farms need access to the gulf. Rivers received the next highest weight, followed by slope. Roads and land cover received smaller weights.

The final suitability raster had a maximum possible score of 110. I then used the Locate Regions tool to identify five regions with a combined area of 3,000 hectares and a minimum distance of 5 kilometers between them.

## A Design Choice I Made and Why

One important design choice was using a weighted suitability model instead of treating every factor equally. Access to salt water is especially important for shrimp farms, so it received the highest weight of 4. Rivers received a weight of 3, slope received 2, and roads and land cover each received a weight of 1.

I also assigned mangroves and built areas a value of NODATA. This was important because the purpose of the project was to identify sustainable farm locations without clearing protected or environmentally important mangrove areas.

Another design choice was selecting five separate regions instead of one large area. The minimum distance of 5 kilometers between regions helped meet the project requirement to keep farms separated and reduce the potential spread of disease.

## A Limitation of This Map

One limitation is that the suitability model depends on the data and weights selected for the analysis. Changing the weights could change which locations receive the highest suitability scores.

Another limitation is that the map does not include every factor needed to build a real shrimp farm. For example, soil conditions, land ownership, construction costs, local regulations, and detailed environmental impacts would need to be studied before choosing a final site.

The model also uses distance to rivers and salt water as measures of access, but being close to water does not automatically mean that a location has the water quality or infrastructure needed for organic shrimp farming.

## What I Would Do Differently

If I were to improve this project, I would include additional environmental information, especially soil conditions, water quality, flood risk, and protected habitat boundaries. These factors would help determine whether the locations identified by the model are practical and environmentally responsible.

I would also research the land ownership and local regulations for the five selected regions. This would help determine whether the land could actually be used for shrimp farming.

Finally, I would test different weights in the suitability model to see whether the same five regions remain the best choices. Comparing different weighting systems would help show how reliable the results are.

Overall, this project demonstrated how GIS can help identify suitable locations for development while considering environmental protection. It showed how multiple geographic factors can be combined into one suitability model to support better land-use decisions.

## Back to All Projects

[Return to the Portfolio Homepage](index.html)
