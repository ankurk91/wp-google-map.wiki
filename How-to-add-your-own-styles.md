# How to add your own styles

* Add these lines of code to your ```functions.php```
```php

// taken from https://snazzymaps.com/style/85413/cartagena
// this should be is a valid json string
$my_map_style = '[{"featureType":"administrative","elementType":"labels.text.fill","stylers":[{"color":"#444444"}]},{"featureType":"administrative.country","elementType":"labels.text","stylers":[{"visibility":"on"},{"saturation":"-48"},{"color":"#3e0000"},{"weight":"0.06"}]},{"featureType":"administrative.country","elementType":"labels.text.stroke","stylers":[{"visibility":"off"}]},{"featureType":"administrative.province","elementType":"labels.text","stylers":[{"color":"#3e0000"},{"visibility":"on"},{"saturation":"100"},{"lightness":"-12"}]},{"featureType":"administrative.locality","elementType":"labels.text","stylers":[{"saturation":"100"},{"lightness":"-4"},{"gamma":"10.00"},{"weight":"0.01"},{"invert_lightness":true},{"color":"#3e0000"}]},{"featureType":"landscape","elementType":"all","stylers":[{"color":"#eed1c3"}]},{"featureType":"landscape.natural","elementType":"all","stylers":[{"saturation":"-11"}]},{"featureType":"poi","elementType":"all","stylers":[{"visibility":"off"}]},{"featureType":"road","elementType":"all","stylers":[{"saturation":"-100"},{"lightness":"6"},{"gamma":"0.65"}]},{"featureType":"road.highway","elementType":"all","stylers":[{"visibility":"off"}]},{"featureType":"road.arterial","elementType":"labels.icon","stylers":[{"visibility":"off"}]},{"featureType":"transit","elementType":"all","stylers":[{"visibility":"off"}]},{"featureType":"water","elementType":"all","stylers":[{"color":"#5f83a4"},{"visibility":"on"}]}]';

add_filter('agm_custom_styles', function ($json) use ($my_own_style) {

    array_push($json, array(
        'id' => '85413', // make sure the id is unique among all styles in styles.json
        'name' => 'cartagena',
        'style' => json_decode($my_map_style, true)
    ));

    return $json;
});

```
* Get more styles from https://snazzymaps.com
* Newly added style should auto appear in style select box on plugin option page
