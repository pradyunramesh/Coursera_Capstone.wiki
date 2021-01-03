### **Introduction/ Business Problem**

The Pfizer Vaccine was recently approved in multiple countries across the world. However, the vaccine has to be stored at temperatures of -70 degrees Celsius, resulting in problems in storage and transportation. Thus, it is necessary that these vaccines are stored in suitable locations across cities to minimize transportation costs and help in the efficient distribution of vaccines to hospitals and health care clinics around the city. This algorithm seeks to identify suitable locations in neighborhoods across Toronto to achieve these objectives.

### **Data**

The project leverages Foursquare location data to identify neighborhoods in New York and suitable locations of storage of vaccines to minimize transportation costs and ensure equitable and efficient distribution of vaccines. The project scrapes the following page (https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DS0701EN-SkillsNetwork/labs/newyork_data.json) to obtain the data that is in the table of postal codes and transform the data into a pandas data frame. 
The data scraped from the given page along with the corresponding latitudes and longitudes of the neighborhoods will be used to plot the neighborhoods using the Folium package on Python. The data frame will then be used to search for hospitals and healthcare centers in the given neighborhoods by making a call to the Foursquare API and leveraging Foursquare location data. 
Data obtained from the web page (https://raw.githubusercontent.com/nychealth/coronavirus-data/master/latest/last7days-by-modzcta.csv) was scraped to obtain the number of Covid-19 cases per neighborhood.

# **Methodology**

1) (https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DS0701EN-SkillsNetwork/labs/newyork_data.json) The given web page was scraped to obtain data about all the neighborhoods in New York along with their corresponding latitudes and longitudes. These neighborhoods are then plotted on a Folium Map.

2) A search query is performed on the Foursquare API to identify hospitals and medical centers in each neighborhood of New York which can distribute the vaccines and act as vaccination or immunization centers. The data frame obtained is then filtered to remove hospitals which cannot act as immunization centers or are no longer running. The hospitals are then plotted on a Folium Map.

3)A K-Means algorithm is run on the dataset of hospitals based on the location of the hospitals (latitude and longitude) and the hospitals are clustered into 5 clusters (The number of clusters can be altered as per requirements and has been selected manually). The centroids of the resultant clusters are then stored in the Solution1 Dataset.

4)Data obtained from the web page (https://raw.githubusercontent.com/nychealth/coronavirus-data/master/latest/last7days-by-modzcta.csv) was scraped to obtain the number of Covid-19 cases per neighborhood. Based on the premise that people in a neighborhood visit the nearest hospital, the approximate number of Covid-19 cases are calculated per hospital. 

