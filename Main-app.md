# General
The mainApp.py is responsible for the creation of the GUI and the graphical representation of the information.
## WeatherApp class
This class includes all the necessary functions for all the operations of the application, some of the more important functions are presented below
### Search function
This function retrieves the location's name from the GUI's search bar, if the location exists it will make a call to the API to get the information needed. It is also responsible for letting the user choose the type of units they wish to see the information in (Standard, Imperial, Metric)
### iconMapper function
A simple function that retrieves the needed icons straight from the API so they can be used in the GUI
### Plot functions
These functions are used to graphically plot the data in the GUI. They give the use the ability to see daily or weekly data of their choice.
### showHistoryData
This function allows the user to see historical data of the area which is done by connecting to the database file.


