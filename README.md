# Fourteener-Summit-Window

The goal of this app is for a user to pick a 14er with a month and the app will tell you predicted lighting near the summit. Using data science concepts to generate predictions and supported by real data. 


Data Sources: 
- 14ner list with name, location, elevation, etc. This will serve as options for the user and some limited data to go off for possible prediction. This will be a CSV file made by hand most likely. 
- Weather data (TDB weather APIs): I will need to pull from many different weather sources to add features to the model. The complexity wil range based on API availability. 
- Lightning data (TDB Lighting API/data source): The most important aspect of this project will be predicting lighting occurance based on location and time. So pulling some kind of lightning frequency will be important. 

Tech Stack: 
- Python: Many of its data science like libraries (pands/SciPy) will be used for making models and processing data
- Fast-API: To pull from APIs I will need a easy and quick to build API layer
- Postgres: Used as the database of the project for most sources
- React: Easy to use and familair front end that work well with the existing tech stack
- Kubernetes/Docker: needed for contanerization and I want to add some exposure to kubernetes


General Build Order/Next Steps: 
-prove there is a pattern that exists 
-determine specific APIs
-build out data and database
-front end build out (premises)
-kubernetes
-test/refine