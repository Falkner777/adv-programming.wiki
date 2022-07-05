# General
The CLI application has almost entirely the same functionality as the GUI one with the exception of the graphical presentation of information. The CLI application delivers the information directly to the terminal. When a user inputs the location's name, they receive basic information about the locations weather and are give a choice of 5 different options:  
  1. To see hourly data  
  2. To see daily data 
  3. To see the data stored in the location's history  
  4. To search for another location  
  5. To exit the application    

  To do so it utilizes various functions some of which will be analyzed below.
## LoadData function
This function is called when a user requests to view history data about the location. It connects to the database and shows the data that is stored about this location for the last 50 days, if that data exists.  

## PrintBasicData function
This function is called the moment a user enters the name of the location of their choice. It retuns the basic information about that location (Temperature, Pressure, Humidity etc.) before asking the user about their next request.  
  
## PrintHourly/PrintDaily
These two functions operate in very similar ways. They are called when the user requests to see daily/weekly data respectively. The data is firstly obtained by the getdailydata/gethourlydata functions in the [WeatherController](https://github.com/Falkner777/adv-programming/wiki/Controllers#weathercontroller) and the print functions are used to display the data to the user, either by hour or by day. The user also once again has the ability to choose the kind of data they prefer to see.


