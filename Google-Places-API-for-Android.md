# Overview

Google Places API for Android enables to get data from the same database used by Google Maps and Google+ Local. This data is the pieces of information amoung places features over 100 million businesses and points of interest that are updated frequently through owner-verified listings and user-moderated contributions.

Google Places API for Android provides various features to developers in order to enhance their app by introducing

* built-in place picker UI widget, allowing users to select a place on an interactive map.
* information about current place that is, the place where the device is last known to be located. The API returns a list of likely places and an indication of the relative likelihood for each place.
* autocomplete feature, which makes entering place's names and addresses easy
* information about a place, including its high quality photo
* interface to add new place to Google's Places database
* interface to report a place
* interface to store the unique ID of a place so that it can be retrieved on demand.

It is important to note that Google Places API for Android is supported by all Android versions. The only prerequisite is that Google Play services component must be installed via the SDK Manager. Please follow the link given in Reference 2 for detailed information. The installed libraries must be added to the project.

The second prerequisite to use Google Places API for Android is that Google API key must be got by registering the app via Google API Console. Getting a key for your app requires several steps. These steps are outlined below, and described in detail in the following sections.

**1. Get information about your app's certificate.**  

The API key is based on a short form of your app's digital certificate, known as its SHA-1 fingerprint. To display the SHA-1 fingerprint for your certificate, first ensure that you are using the right certificate. There are two types of certificate; namely, debug certificate and release certificate. If the project is built in debug mode, debug certificate created automatically. On the other hand, release certificate is generated when the project is built in release mode by Android SDK tools. Also, by using keytool program, this certificate can be generated. It is important to note that when the app is released, release certificate must be used. 

2. Register a project in the Google API Console and add the Google Places API for Android as a service for the project.
3. Request a key.
4. Add the key to your app by adding an element to your app manifest.


# References
1. https://developers.google.com/places/android-api/start
2. https://developers.google.com/android/guides/setup
3. https://developers.google.com/places/android-api/signup



