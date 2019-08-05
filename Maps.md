We have a set of different maps for you! Google Maps, Yandex Maps, Leaflet Maps and AmCharts all already included in project!

## Components

* **google-map**
* **yandex-map**
* **leaflet-map**
* **bubble-map**
* **line-map**

> Some of them however require you to provide **personal API keys**. More info on how exactly can be found [here](https://github.com/epicmaxco/vuestic-admin/blob/develop/docs/pre-production.md).

# google-map

```html
<google-map/>
```

[Find DOCs here!](https://developers.google.com/maps/documentation/javascript/?hl=en)  
[Find DOCs here!](https://developers.google.com/maps/documentation/javascript/?hl=en) 

# yandex-map

```html
<yandex-map
  :use-object-manager:="true"
  :coords="[55.2, 38.8]"
  :zoom="8"
  :behaviors="['default']"
  :controls="['trafficControl','zoomControl', 'geolocationControl','fullscreenControl', 'searchControl']"
  placemarks="placemarks"
  map-type="hybrid"
/>
```

[Find DOCs here!](https://github.com/PNKBizz/vue-yandex-map)  
[Find DEMOs here!](http://vuestic.epicmax.co/#/admin/maps/yandex-maps)

# leaflet-map
```html
<leaflet-map/>
```

[Find DOCs here!](http://leafletjs.com/reference-1.2.0.html)  
[Find DEMOs here!](http://vuestic.epicmax.co/#/admin/maps/leaflet-maps)  

# bubble-map
```html
<bubble-map
  :map-data="bubbleMapData"
/>
```

# line-map
```html
<line-map
  :map-data="lineMapData"
/>
```

[Find DOCs here!](https://docs.amcharts.com/3/javascriptmaps)  
[Find DEMOs here](http://vuestic.epicmax.co/#/admin/maps/bubble-maps) and [here!](http://vuestic.epicmax.co/#/admin/maps/line-maps)