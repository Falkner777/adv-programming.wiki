
## coordController
coordController.py is used to get a city's longitude and latitude when giver a city's name. This is done through a call to the API which includes the city's name. The answer to the call is a json file which includes information about the given city. From that json file we can exctract the information about the longitude and latitude and return it whenever the function is called.  

## weatherController
weatherController.py is used to get information about the weather of the given city. It uses 3 different functions to do so. Firstly the "getWeatherCity" function, when given a city's name will return a json file including data about the city's current weather. The getHourlyData and getDailyData functions operate in similar ways. Given a city's name they return daily/hourly data about the weather of that city for the next 7 days or 24 hours respectively.   

## mapController
mapController.py is responsible for the depiction of the data on weather maps. It uses a function called "setmap" whose operation will be described step by step below:  
  
1. Gets the name of the location and the layer of the map as input and using that retrieves the coordinates of the location to determine its tile on the map
2. Makes a call to the API in order to get the image data and saves that data as a png file
3. It then re-loads that image to create the tile object as well as determine the coordinates of the bounding polygon (minimum and maximum longitude and latitude)
4. It creates a folium map and places the image overlay on it as well as the tile layers
5. Last it adds a minimap, a marker and saves the map as an HTML file