# Fourteener-Summit-Window

The goal of this app is for a user to pick a 14er with a month and the app will tell you historical lightning risk lighting near the summit. Using data science concepts and supported by real data. 


Data Sources: 
- 14er list with name, location, elevation, etc. This will serve as options for the user and some limited data to go off. This will be a CSV file made by hand most likely. 
- Weather data (Open-Meteo weather APIs): I will need to pull from many different weather sources to add features to the model. The complexity wil range based on API availability. 
- Lightning data (NOAA GOES GLM Lightning API/data source): The most important aspect of this project will be predicting lighting occurance based on location and time. So pulling some kind of lightning frequency will be important. 

Chosen API's (for now): 
- NOAA GOES GLM: I landed on this API becuase it is entirely free and unlimited. Other altrnatives have some kind of limit or restriction of access. This meets my requirements of mapping lightning data in my given areas. It's better for the data science aspect of this project compared to another alternatives I looked at like Xweather. It is very limited for data past the Americas. That goes beyond the scope of this project but should be noted if expanded upon later. Data is returned in NetCDF files rather than the typical JSON so that will need to be dealt with.
- Open-Meteo will be used as the weather API. For many of the same reasons as NOAA. This is completly free and I can make 10,000 free requests a day. Data is returned in the typical JSON which makes this aspect a little easier but should be noted I likely won't be able to reuse same parts from NOAA. Again, this lends more to the data science/possible ML expansion I want to have with this project compared to some other API options. 

Tech Stack: 
- Python: Many of its data science like libraries (pands/SciPy) will be used for making models and processing data
- Fast-API: To pull from APIs I will need a easy and quick to build API layer
- Postgres: Used as the database of the project for most sources
- React: Easy to use and familiar front end that work well with the existing tech stack
- Kubernetes/Docker: needed for containerization and I want to add some exposure to kubernetes


General Build Order/Next Steps: 
- determine specific APIs
- prove there is a pattern that exists (python notebooke)
- build out data and database
- front end build out (premises)
- kubernetesc
- test/refine