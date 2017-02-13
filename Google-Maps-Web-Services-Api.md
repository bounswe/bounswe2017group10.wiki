##Directions API

* The Google Maps Directions API is a tool that **plans a route between locations and calculates the time required for the travel considering several transportation modes** such as driving, cycling, walking and transit.

* This service is available as part of the client-side in JavaScript and for the server side in Java, Python, Go, Node.js; but in this research I mainly examined **Google Maps JavaScript API.**

* By purchasing a key, it is possible to use this client library in another Project. After adding this tool to the Project, its objects and functions become available. Here is an example:

* You can calculate directions by using the **DirectionsServiceobject**. This object communicates with the Google Maps API Directions Service which receives direction requests and returns computed results.

     The **DirectionsRequest object** literal contains the following fields:

    {

     origin: LatLng | String | google.maps.Place,

     destination: LatLng | String | google.maps.Place,

     travelMode: TravelMode,

     transitOptions: TransitOptions,

     drivingOptions: DrivingOptions,

     unitSystem: UnitSystem,

     waypoints[]: DirectionsWaypoint,

     optimizeWaypoints: Boolean,

     provideRouteAlternatives: Boolean,

     avoidHighways: Boolean,

     avoidTolls: Boolean,

     region: String

   }

*  There are also **TransitOptions** and **DrivingOptions** objects but I believe one example would be sufficient to summarize how it works, you can always visit https://developers.google.com/maps/documentation/javascript/directions for further information.

##Distance Matrix API

*  Google's Distance Matrix service also computes travel distance and journey duration between multiple origins and destinations using a given mode of travel.

* It also has TravelModes, TransitOptions, DrivingOptions similar to the Directions API. But as a difference Distance Matrix service **does not return detailed information**. Route information, including polylines and textual directions, can be obtained by passing the desired single origin and destination to the _Directions Service._

* An example call might be:

   var origin1 = new google.maps.LatLng(55.930385, -3.118425); 

   var origin2 = 'Greenwich, England';

   var destinationA = 'Stockholm, Sweden';

   var destinationB = new google.maps.LatLng(50.087692, 14.421150);

   var service = new google.maps.DistanceMatrixService();

   service.getDistanceMatrix(

   {

       origins: [origin1, origin2],

       destinations: [destinationA, destinationB],

       travelMode: 'DRIVING',

       transitOptions: TransitOptions,

       drivingOptions: DrivingOptions,

       unitSystem: UnitSystem,

       avoidHighways: Boolean,

       avoidTolls: Boolean,

    }, callback);

* You can visit https://developers.google.com/maps/documentation/javascript/distancematrix for a detailed documentation.

 ##Elevation API

Elevation API returns a response in JSON format after making a request with special API key.

Here is a sample of how the response looks like:

<pre><code>
{
   "results" : [
      {
         "elevation" : 1608.637939453125,
         "location" : {
            "lat" : 39.73915360,
            "lng" : -104.98470340
         },
         "resolution" : 4.771975994110107
      }
   ],
   "status" : "OK"
}
</code></pre>
This API is also available for Java client, Python client and Nodejs client.

##Geocoding API

<b>Geocoding</b> enables us to convert location addresses into geographic coordinates(longitude, latitude, etc...), which we can use the coordinates as markers then.

<b>Reverse geocoding</b> is exactly the reverse operation of geocoding, that is, it converts geographical coordinates into human-readable addresses. Place IDs uniquely identify a place in the Google Places database and on Google Maps. The Google Maps Geocoding API's reverse geocoding service also lets you find the address for a given place ID.

Below is an example of how geocoding response looks like in JSON format:

<code><pre>
{
   "results" : [
      {
         "address_components" : [
            {
               "long_name" : "1600",
               "short_name" : "1600",
               "types" : [ "street_number" ]
            },
            {
               "long_name" : "Amphitheatre Pkwy",
               "short_name" : "Amphitheatre Pkwy",
               "types" : [ "route" ]
            },
            {
               "long_name" : "Mountain View",
               "short_name" : "Mountain View",
               "types" : [ "locality", "political" ]
            },
            {
               "long_name" : "Santa Clara County",
               "short_name" : "Santa Clara County",
               "types" : [ "administrative_area_level_2", "political" ]
            },
            {
               "long_name" : "California",
               "short_name" : "CA",
               "types" : [ "administrative_area_level_1", "political" ]
            },
            {
               "long_name" : "United States",
               "short_name" : "US",
               "types" : [ "country", "political" ]
            },
            {
               "long_name" : "94043",
               "short_name" : "94043",
               "types" : [ "postal_code" ]
            }
         ],
         "formatted_address" : "1600 Amphitheatre Parkway, Mountain View, CA 94043, USA",
         "geometry" : {
            "location" : {
               "lat" : 37.4224764,
               "lng" : -122.0842499
            },
            "location_type" : "ROOFTOP",
            "viewport" : {
               "northeast" : {
                  "lat" : 37.4238253802915,
                  "lng" : -122.0829009197085
               },
               "southwest" : {
                  "lat" : 37.4211274197085,
                  "lng" : -122.0855988802915
               }
            }
         },
         "place_id" : "ChIJ2eUgeAK6j4ARbn5u_wAGqWA",
         "types" : [ "street_address" ]
      }
   ],
   "status" : "OK"
}
</code></pre>

Below is an example of how geocoding response looks like in JSON format:

<code><pre>
{
   "results" : [
      {
         "address_components" : [
            {
               "long_name" : "277",
               "short_name" : "277",
               "types" : [ "street_number" ]
            },
            {
               "long_name" : "Bedford Avenue",
               "short_name" : "Bedford Ave",
               "types" : [ "route" ]
            },
            {
               "long_name" : "Williamsburg",
               "short_name" : "Williamsburg",
               "types" : [ "neighborhood", "political" ]
            },
            {
               "long_name" : "Brooklyn",
               "short_name" : "Brooklyn",
               "types" : [ "sublocality", "political" ]
            },
            {
               "long_name" : "Kings",
               "short_name" : "Kings",
               "types" : [ "administrative_area_level_2", "political" ]
            },
            {
               "long_name" : "New York",
               "short_name" : "NY",
               "types" : [ "administrative_area_level_1", "political" ]
            },
            {
               "long_name" : "United States",
               "short_name" : "US",
               "types" : [ "country", "political" ]
            },
            {
               "long_name" : "11211",
               "short_name" : "11211",
               "types" : [ "postal_code" ]
            }
         ],
         "formatted_address" : "277 Bedford Avenue, Brooklyn, NY 11211, USA",
         "geometry" : {
            "location" : {
               "lat" : 40.714232,
               "lng" : -73.9612889
            },
            "location_type" : "ROOFTOP",
            "viewport" : {
               "northeast" : {
                  "lat" : 40.7155809802915,
                  "lng" : -73.9599399197085
               },
               "southwest" : {
                  "lat" : 40.7128830197085,
                  "lng" : -73.96263788029151
               }
            }
         },
         "place_id" : "ChIJd8BlQ2BZwokRAFUEcm_qrcA",
         "types" : [ "street_address" ]
      }
   ],
   "status" : "OK"
}
</code></pre>

##Geolocation API 

After making a request to server, we get a response which contains location and accuracy radius data based on 
which cell towers and WiFi nodes can be detected by movile client. Both request and response are in JSON format.

<h3>Request body</h3>

The request body must be formatted as JSON. The following fields are supported, and all fields are optional:

homeMobileCountryCode: The mobile country code (MCC) for the device's home network.
homeMobileNetworkCode: The mobile network code (MNC) for the device's home network.
radioType: The mobile radio type. Supported values are lte, gsm, cdma, and wcdma. While this field is optional, it should be included if a value is available, for more accurate results.
carrier: The carrier name.
considerIp: Specifies whether to fall back to IP geolocation if wifi and cell tower signals are not available. Note that the IP address in the request header may not be the IP of the device. Defaults to true. Set considerIp to false to disable fall back.
cellTowers: An array of cell tower objects. See the Cell Tower Objects section below.
wifiAccessPoints: An array of WiFi access point objects. See the WiFi Access Point Objects section below.

<code><pre>
{
  "homeMobileCountryCode": 310,
  "homeMobileNetworkCode": 410,
  "radioType": "gsm",
  "carrier": "Vodafone",
  "considerIp": "true",
  "cellTowers": [
    {
      "cellId": 42,
      "locationAreaCode": 415,
      "mobileCountryCode": 310,
      "mobileNetworkCode": 410,
      "age": 0,
      "signalStrength": -60,
      "timingAdvance": 15
    }
  ],
  "wifiAccessPoints": [
    {
     "macAddress": "00:25:9c:cf:1c:ac",
     "signalStrength": -43,
     "age": 0,
     "channel": 11,
     "signalToNoiseRatio": 0
    }
  ]
}
</code></pre>

<h3>Geolocation responses</h3>

A successful geolocation request will return a JSON-formatted response defining a location and radius.

location: The user’s estimated latitude and longitude, in degrees. Contains one lat and one lng subfield.
accuracy: The accuracy of the estimated location, in meters. This represents the radius of a circle around the given location.

<code><pre>
{
  "location": {
    "lat": 51.0,
    "lng": -0.1
  },
  "accuracy": 1200.4
}
</code></pre>

<h3>Errors</h3>

In the case of an error, a standard format error response body will be returned and the HTTP status code will be set to an error status.

The response contains an object with a single error object with the following keys:

code: This is the same as the HTTP status of the response.
message: A short description of the error.
errors: A list of errors which occurred. Each error contains an identifier for the type of error (the reason) and a short description (the message).
For example, sending invalid JSON will return the following error:

<code><pre>
{
 "error": {
  "errors": [
   {
    "domain": "global",
    "reason": "parseError",
    "message": "Parse Error",
   }
  ],
  "code": 400,
  "message": "Parse Error"
 }
}
</code></pre>

## The Google Places API

The Google Places API Web Service is a service that returns information about places — defined within this API as establishments, geographic locations, or prominent points of interest — using HTTP requests.

6 place requests are available:

 *   **Place Searches** return a list of places based on a user's location or search string.
 *   **Place Details** requests return more detailed information about a specific Place, including user reviews.
 *   **Place Add** allow you to supplement the data in Google's Places database with data from your application.
 *   **Place Photos** gives you access to the millions of Place related photos stored in Google's Place database.
 *   **Place Autocomplete** can be used to automatically fill in the name and/or address of a place as you type.
 *   **Query Autocomplete** can be used to provide a query prediction service for text-based geographic searches, by returning suggested queries as you type.

Each of the services is accessed as an HTTP request, and returns either an JSON or XML response. All requests to a Places service must use the https:// protocol, and include an API key.

## Google Maps Roads API

The Google Maps Roads API identifies the roads a vehicle was traveling along and provides additional metadata about those roads.

The Google Maps Roads API allows you to map GPS coordinates to the geometry of the road, and to determine the speed limit along those road segments.

This api exposes 3 services:
* **Snap to roads** This service returns the best-fit road geometry for a given set of GPS coordinates. 
* **Nearest roads** This service returns individual road segments for a given set of GPS coordinates.
* **Speed limits** This service returns the posted speed limit for a road segment. 

## The Google Maps Time Zone API

The Google Maps Time Zone API provides time offset data for locations on the surface of the earth. You request the time zone information for a specific latitude/longitude pair and date. The API returns the name of that time zone, the time offset from UTC, and the daylight savings offset.



Getting Started

The Google Maps Time Zone API provides time offset data for locations on the surface of the earth. You request the time zone information for a specific latitude/longitude pair and date. The API returns the name of that time zone, the time offset from UTC, and the daylight savings offset.
Sample request and response

You access the Google Maps Time Zone API through an HTTPS interface, with requests constructed as a URL string, using latitude/longitude coordinates to specify the location, a timestamp to specify the date, and your API key.

The following example requests the time zone data for Washington, DC, USA, on March 15, 2016, in JSON format:

``https://maps.googleapis.com/maps/api/timezone/json?location=38.908133,-77.047119&timestamp=1458000000&key=YOUR_API_KEY``

You can test this by entering the URL into your web browser. The response includes the time zone data for the specified location and date 

Below is a sample response, in JSON:
<code><pre>
{
   "dstOffset" : 3600,
   "rawOffset" : -18000,
   "status" : "OK",
   "timeZoneId" : "America/New_York",
   "timeZoneName" : "Eastern Daylight Time"
}
</code></pre>