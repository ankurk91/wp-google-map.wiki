This plugin expose some global vars that allows you to interact with generated map.
All exposed variables are named spaced in ```AGM``` global variable.
You can place this code in your ```footer.php```, just before ```</body>``` tag.

### Examples
**Wait for Google map to be loaded**
```js
window.addEventListener('agm.loaded', function (e) {
    // do something after map is loaded
    console.log(window.AGM);
}, false);
```

**Add Transit layer to map**
```js
window.addEventListener('agm.loaded', function (e) {    
    var transitLayer = new google.maps.TransitLayer();
    transitLayer.setMap(window.AGM.map);
}, false);
```

**Enable mouse wheel only on when you click on map**
```js
window.addEventListener('agm.loaded', function (e) {    
    var map = window.AGM.map;
    google.maps.event.addListener(map, 'click', function (event) {
      map.setOptions({scrollwheel: true});
    });
  }, false);
```

**Change marker icon**
```js
// https://developers.google.com/maps/documentation/javascript/markers
window.addEventListener('agm.loaded', function (e) {
  var marker = window.AGM.marker;
  // adjust these according to your needs
  var iconObject = {
    url: '/img/marker.png',
    size: new google.maps.Size(48, 48),
    origin: new google.maps.Point(0, 0),
    anchor: new google.maps.Point(17, 34),
    scaledSize: new google.maps.Size(128, 128),
  };
  marker.setIcon(iconObject);
}, false);
```