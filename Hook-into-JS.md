This plugin expose some global vars that allows you to interact with generated map.
All exposed variables are named spaced in ```AGM``` global variable.


### Examples
**Wait for Google map to be loaded**
```js
window.addEventListener('agm.loaded', function (e) {
    // do something after map is loaded
    console.log(AGM);
}, false);
```

**Add Transit layer to map**
```js
window.addEventListener('agm.loaded', function (e) {    
    var transitLayer = new google.maps.TransitLayer();
    transitLayer.setMap(AGM.map);
}, false);
```

**Enable mouse wheel only on click**
```js
window.addEventListener('agm.loaded', function (e) {    
    var map = AGM.map;
    google.maps.event.addListener(map, 'click', function (event) {
      map.setOptions({scrollwheel: true});
    });
  }, false);
```
