Blog Post

![](https://github.com/elley8281/Coursera_Capstone/blob/master/Screenshot%202021-05-19%20at%2021.24.38.png)

The above picture shows the end product of my capstone project. This is a map showing similar natural neighbourhoods of Edinburgh based on the types of food venues present in each. 
If you click on the following link you can try this map out for yourself by downloading the html file and opening it in a web browser:
https://github.com/elley8281/Coursera_Capstone/blob/master/ProjectMap.html

When the markers are clicked a popup is displayed giving the name of the natural neighbourhood and the three most common food venue categories in that area.

![](https://github.com/elley8281/Coursera_Capstone/blob/master/Screenshot%202021-05-19%20at%2021.39.51.png)

I used the contains method from the Geopandas library to ensure that the venues I had searched for on foursquare were linked to the correct natural neighbourhoods. You can find out more about this method here: https://geopandas.org/docs/reference/api/geopandas.GeoSeries.contains.html.

I used open data from the City of Edinburgh Council website to define the boundaries of the natural neighbourhoods. Natural neighbourhood boundaries are defined using data from surveys with residents. I decided to use these to represent the boundaries between areas as these are where people who live in Edinburgh feel the edges of the neighbourhoods are and this seemed like an effective way to quantify areas that might really have differences between them. You can find this data and more here: https://data.edinburghcouncilmaps.info

I used the search endpoint from the Foursquare API to find food venues near the centroids of these neighbourhoods and then used the contains method from the Geopandas library to ensure that the venues I had searched for on foursquare were linked to the correct natural neighbourhoods. You can find out more about this method here: https://geopandas.org/docs/reference/api/geopandas.GeoSeries.contains.html.

I used k-means clustering to cluster neighbourhoods together into 15 subsets based on the proportions of the various food venues present in each, including only venue categories of which there were more than 6 in the whole of Edinburgh.