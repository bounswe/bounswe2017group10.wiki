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
