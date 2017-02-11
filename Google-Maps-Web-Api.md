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
[iframes](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe).
