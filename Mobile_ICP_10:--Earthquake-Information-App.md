Name: **Mehmet Acikgoz**

Student Id: **01**

**Lesson Overview:**

This lesson helps understand some crucial aspects of Android, such as fetching JSON data from APIs, parsing the JSON data, handling errors, using the Async Task Class, and some Java elements and usage of ListView

**Earthquake Info App:** Displaying the recent earthquake information


**Programming elements:**
RESTful Services, ListView, Adapter, Recycling, Multi-Threading, and Async Task


[More info](https://medium.com/hootsuite-engineering/asynchronous-android-programming-the-good-the-bad-and-the-ugly-c48a0b73665f)


***
# Task : Earthquake information application
The earthquake information application which lists the earthquakes that have occurred at present and time (the most recent) and shows it's magnitude. Once clicked on it, it redirects us to the USGS page which shows more details along with interactive maps.

[Please feel free to click the link to see the source code ](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Mobile/ICP_10/SourceCode/EarthquakeApp.zip)

### TODO 1,2,3
In the following class, the connection has been established with the USGS website and response is stored in JSON format. From the JSON file, the required results/attributes are extracted and used for showing the results in the application.

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Mobile/ICP_10/Documentation/1.png)

### TODO 4
A new intent created to follow the URI of an earthquake selected by the user.

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Mobile/ICP_10/Documentation/2.png)

### TODO 5
The lines to make internet permissions available are added.

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Mobile/ICP_10/Documentation/3.png)


Below is the main page of the application. It shows the list of locations of the quake. 

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Mobile/ICP_10/Documentation/4.png)

When clicked on any of the list items, the details about the earthquake are given in the USGS website

![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Mobile/ICP_10/Documentation/5.png)

When we scroll down the website we can see the location on a map.
![](https://github.com/acikgozmehmet/Web-Mobile_Programming/blob/main/Mobile/ICP_10/Documentation/6.png)