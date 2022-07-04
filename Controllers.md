
## coordController
coordController.py is used to get a city's longitude and latitude when giver a city's name. This is done through a call to the API which includes the city's name. The answer to the call is a json file which includes information about the given city. From that json file we can exctract the information about the longitude and latitude and return it whenever the function is called.
## weatherController
weatherController.py is used to get information about the weather of the given city. It uses 3 different functions to do so. Firstly the "getWeatherCity" function, when given a city's name will return a json file including data about the city's current weather. The getHourlyData and getDailyData functions operate in similar ways. Given a city's name they return daily/hourly data about the weather of that city for the next 7 days or 24 hours respectively. 
## mapController