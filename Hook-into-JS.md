This plugin expose some global vars that allows you to interact with generated map.
All exposed variables are named spaced in ```AGM``` global variable.


###Examples
**Wait for Google map to be loaded**
```js
window.addEventListener('agm.loaded', function (e) {
    // do something after map is loaded
}, false);
```

**Do something with exposed variables**
```js
window.addEventListener('agm.loaded', function (e) {
    console.log(window.AGM);
}, false);
```