Web section of Google Maps API is filled with features to get you started with embedding and manipulating
Google maps on your website. It simply is separated into 5 sections;

---

## Maps Javascript API

This part of the API provides required tooling to embed a Google map into your website asynchronously
in desired container of your html. It lets you manipulate the map and the data on the map via Javascript code.
We can add initial location of the map, any amount of [markers](#marker) and [marker clusters](#marker-cluster).

##### Marker
In Google Maps API, you can place markers to denote a location on the map. This marker is not just an
arbitrary visual element, but also a data container which can hold text as well as image. For instance,
a use-case can be marking each museum in a city with the mark containing meta-data of that museum.

##### Marker Cluster
Marker clusters are simply shapes denoting a group of markers. The number on that specific cluster means how many
markers does that cluster is keeping. When anyone zooms into a cluster, markers appear. This lessens performance
issues caused by multiple markers that are relatively close, when we zoomed out.

## Maps Embed API

Embed API lets us embed a Google Map without writing a single line of Javascript code. This API makes use of
[iframes](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe), with provided map options via
[query parameters](https://en.wikipedia.org/wiki/Query_string) of the url in `src` attribute of the iframe.

There are several map modes while embedding a Google Map:

##### Place Mode

This mode displays a single place, illustrated with a marker on the map. We provide place information via `q`
parameter while writing our query parameters in the `src` attribute of the iframe.

##### Directions Mode

This mode illustrates a path between 2 or more points, and can also give information about distance and travel time.
We provide `origin` and `destination` information as query parameters, as well as an optional `avoid` parameter.
With making use of `avoid` parameter, we can avoid tolls, highways and/or ferries on our path.

##### Search Mode

This mode simply displays places of a search result. It's suggested to type search query as we would type it
in a Google search.

##### View Mode

This is the raw viewing mode without any marker or paths, to which we can provide options such as `center`,
`zoom` and `maptype`. These parameters are self-explatory.

##### Street View Mode

This mode allows you to embed Google Street View to your website with an iframe. We provide a `location` and other
adjustment parameters, and we've got a Google Street View for that location!

## Street View Image API

With this Api, we can embed a **Street View Image** without needing the use of javascript. "Image" part is important
since the embedded view is static (ie. not interactive). We can provide necessary information of the street view, and
we get an image back as a response to our embedded iframe.

## Static Maps API

This Api lets you get an image of a spesific view of map based on parameters you provide through the `src` field
of the iframe you are loading map on. This Api also does not require any javascript code to work. You can
provide these parameters to conceptualise the map:

`center`, `zoom`, `size`, `scale`, `format`, `maptype`, `language`, `region`, `markers`, `path`, `visible`,
`style`, `key` and `signature`. Since these parameters are self-explatory, there is no need to illustrate each
one of them. If you wish, they are already documented
[here](https://developers.google.com/maps/documentation/static-maps/intro#URL_Parameters).

## Places Library

This library gives us bindings of some bindings for useful methods that we can use to utilise Google Maps API within our Javascript codebase. We can use this library to search for or retrieve details of some place dynamically within our web application.

##### Place Searches

We have 4 kinds of searches that we can perform in this category:

* **Nearby Search**: You provide a keyword or type, and it responds with a list of nearby places based on client user's current location and query you provided.

* **Text Search**: You provide a text, as you would do to perform a Google search, and it retrieves a list of places based on relevant results.

* **Radar Search**: As you might guess, it searches given keyword or types in a radius that you also provide when making your request.

* **Place Details**: Once you got the list of places by making use of any methods mentioned above, it's expected that you would want detailed information about that place. Why? For the sake of optimisation, list resources often prefer not to give all the detailed information about nodes in a list, but rather they include their summary. 