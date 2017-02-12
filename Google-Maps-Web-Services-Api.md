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
