# **Introduction/ Business Problem**

The Pfizer Vaccine was recently approved in multiple countries across the world. However, the vaccine has to be stored at temperatures of -70 degrees Celsius, resulting in problems in storage and transportation. Thus, it is necessary that these vaccines are stored in suitable locations across cities to minimize transportation costs and help in the efficient distribution of vaccines to hospitals and health care clinics around the city. This algorithm seeks to identify suitable locations in neighborhoods across New York to achieve these objectives.

# **Data**

The project leverages Foursquare location data to identify neighborhoods in New York and suitable locations of storage of vaccines to minimize transportation costs and ensure equitable and efficient distribution of vaccines. The project scrapes the following page (https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DS0701EN-SkillsNetwork/labs/newyork_data.json) to obtain the data that is in the table of postal codes and transform the data into a pandas data frame. 
The data scraped from the given page along with the corresponding latitudes and longitudes of the neighborhoods will be used to plot the neighborhoods using the Folium package on Python. The data frame will then be used to search for hospitals and healthcare centers in the given neighborhoods by making a call to the Foursquare API and leveraging Foursquare location data. 
Data obtained from the web page (https://raw.githubusercontent.com/nychealth/coronavirus-data/master/latest/last7days-by-modzcta.csv) was scraped to obtain the number of Covid-19 cases per neighborhood.

# **Methodology**

1) (https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DS0701EN-SkillsNetwork/labs/newyork_data.json) The given web page was scraped to obtain data about all the neighborhoods in New York along with their corresponding latitudes and longitudes. These neighborhoods are then plotted on a Folium Map.

2) A search query is performed on the Foursquare API to identify hospitals and medical centers in each neighborhood of New York which can distribute the vaccines and act as vaccination or immunization centers. The data frame obtained is then filtered to remove hospitals which cannot act as immunization centers or are no longer running. The hospitals are then plotted on a Folium Map.

3) A K-Means algorithm is run on the dataset of hospitals based on the location of the hospitals (latitude and longitude) and the hospitals are clustered into 5 clusters (The number of clusters can be altered as per requirements and has been selected manually). The centroids of the resultant clusters are then stored in the Solution1 Dataset.

4) Data obtained from the web page (https://raw.githubusercontent.com/nychealth/coronavirus-data/master/latest/last7days-by-modzcta.csv) was scraped to obtain the number of Covid-19 cases per neighborhood. Based on the premise that people in a neighborhood visit the nearest hospital, the approximate number of Covid-19 cases admitted to a hospital are calculated. 

5) A K-Means algorithm is run on the dataset of hospitals based on the location and number of Covid-19 cases and the hospitals are clustered into 5 clusters such that each cluster represents a group of hospitals relatively close to one another and provide approximately the same amount of COVID-19 vaccines in order to break the chain of transmission of COVID-19. (The number of clusters can be altered as per requirements and has been selected manually. The weight of each feature can also be selected manually). The centroids of the resultant clusters are stored in Solution2 dataset.

6) A search query is used in the foursquare API to calculate the nearest storage facilities for each centroid in the Solution1 dataset and Solution2 dataset.

**# Results**

Locations of storage facilities which could act as regional centers of distribution of COVID-19 vaccines were obtained. Solution1 Dataset provided the locations of storage facilities after a K-Means algorithm based only on the location of the given hospitals. Solution2 Dataset provided the locations of storage facilities after K-Means algorithm based on the location and number of Covid-19 cases admitted to a hospital.

**# Discussion**

A key assumption made in the making of this project was that people in a neighborhood choose to go to the nearest hospital. However, there are a lot of other factors which may affect the choice of a hospital such as ratings, quality of service as well as personal experiences.

# **Conclusion**

The project gives us locations of different storage facilities which can be used as regional distribution centers for the Covid-19 vaccine. This program helps identify suitable locations to help minimize transportation costs and help in the efficient distribution of vaccines to hospitals and health care clinics around the city.