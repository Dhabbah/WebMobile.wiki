# Students Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Khalid Dhabbah| 12 | kmdk2t@mail.umkc.edu |

# Introduction
This ICP was focused on how to use RESTful Services, ListView, Adapter, Recycling, Multi-Threading, and Async Task.

# Objectives 
- **Earthquake Info App:** Create a mobile application with the following requirements.

## Task
1. The main activity should be a list of earthquakes with information as shown [here](https://umkc.app.box.com/s/shou61lht85is95gurnitc8sb8o9hv3g).

2. On clicking any item Earthquake, the user must be directed to the webpage of USGS which contains further information about the earthquake in the web browser.

3. Follow all the three TODO instructions in the **QueryUtils.java** file and two more TODO instructions in the **EarthquakeActivity.java** file and **AndroidManifest.xml** to complete the functionality.

# Implementation

First, We have to enabled the internet permission in AndroidManifest.xml using the below line:
```sh
 <uses-permission android:name="android.permission.INTERNET"/>
```
![image1](https://raw.githubusercontent.com/Dhabbah/WebMobile/master/M2ICP3/Documentation/in1.PNG)

Second, in order to get the data from the JSON file, we need to have the HttpConnection request.
```sh
  url = new URL(requestUrl);
            HttpURLConnection HttpConnection = (HttpURLConnection) url.openConnection();
            HttpConnection.setReadTimeout(10000);
            HttpConnection.setConnectTimeout(15000);
            HttpConnection.setRequestMethod("GET");
            HttpConnection.connect();
```
Then we should be able to get the data and store it in an object so that we can extract the values of "mag","place","time","url" for every earth quake .

### The following displays the activity where the information about earthquakes shows.

![image1](https://raw.githubusercontent.com/Dhabbah/WebMobile/master/M2ICP3/Documentation/1.PNG)

### Here is when you click on any item
![image1](https://raw.githubusercontent.com/Dhabbah/WebMobile/master/M2ICP3/Documentation/2.PNG)

# Conclusion
That concludes my implementation for ICP 3 in Module 2.  I successfully met all the requirements, and I will continue to learn about Android application development.