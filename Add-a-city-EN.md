1. Prepare data and push it to the repo

2. Add city to https://github.com/nextgis/metro4all/blob/master/frontend/conf/Config.php
  * title - city name
  * lat - latitude
  * lon - longitude
  * route_css_class - css class including link to city metro logo

Example:
```php
'waw' => array(
        'title' => 'Warsaw',
        'lat' => 52.233333,
        'lon' => 21.016667,
        'route_css_class' => 'city-3'
)
```

3. Add city to css: https://github.com/nextgis/metro4all/blob/master/frontend/css/metro4all.css

Example:
```php
.metro-logo-min a {
    background-image: url(../img/metro-logo-min.png);
    padding-left: 50px !important;
}
```

3. Add city metro logo graphics to https://github.com/nextgis/metro4all/blob/master/frontend/img/

4. Add city to https://github.com/nextgis/metro4all/blob/master/web/backend.py

5. git pull on the server

6. restart the service