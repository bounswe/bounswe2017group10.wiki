## Overview of Google Maps iOS API
In a nutshell Google Maps API handles 
* Access to the Google Maps servers
* Map display
* Response to user gestures such as clicks and drags.
 You can also add markers, polylines, ground overlays and info windows to your map. These objects provide additional information for map locations, and allow user interaction with the map.   

## Developer's Guide  
### Prerequsites
To build a project using the Google Maps SDK for iOS requires at least Xcode 7.3 with a target SDK of 8.0 or later (note that setting a target SDK of 8.0 or later will not prevent your app from running on iOS 7.0).  
To use the Google Maps SDK for iOS, you must register your app project on the Google API Console and get a Google API key which you can add to your app.   
Applications that use the Google Maps URL scheme require that the target device has Google Maps for iOS installed.  

### Examples and Sample Code
Here are some sample codes to do some basic things:  

Create a map and set it as the view in loadView().   
`// Create a GMSCameraPosition that tells the map to display the  `  
`// coordinate -33.86,151.20 at zoom level 6.  `  
let camera = GMSCameraPosition.camera(withLatitude: -33.86, longitude: 151.20, zoom: 6.0)  
let mapView = GMSMapView.map(withFrame: CGRect.zero, camera: camera)  
view = mapView  
Add a marker to the map in loadView().    

`// Creates a marker in the center of the map.  `  
let marker = GMSMarker()  
marker.position = CLLocationCoordinate2D(latitude: -33.86, longitude: 151.20)  
marker.title = "Sydney"  
marker.snippet = "Australia"  
marker.map = mapView  

This piece of code will display a Google map with a marker to indicate a particular location.   
With the use of functions to manipulate the properties of the map and the marker we just added with just one line for each property is very simple and convenient for the developer.
So much easier with the use of Maps API than programming a maps app inside your app.

For further info head over to: https://developers.google.com/maps/documentation/ios-sdk/map