## Prepare data

https://github.com/nextgis/metro4all/wiki/Prepare-Update-data

Push it to the repo

## Add city to config.php

https://github.com/nextgis/metro4all/blob/master/frontend/conf/Config.php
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

##Add city to css

https://github.com/nextgis/metro4all/blob/master/frontend/css/metro4all.css

Example:
```css
.metro-logo-min a {
    background-image: url(../img/metro-logo-min.png);
    padding-left: 50px !important;
}
```

##Add city metro logo graphics

https://github.com/nextgis/metro4all/blob/master/frontend/img/

##Add city to backend

Edit:

https://github.com/nextgis/metro4all/blob/master/web/backend.py

##Restart

```bash
sudo git pull
sudo chmod +x metroaccess/web/backend.py
sudo chmod +x metroaccess/web/fcgi.py
sudo supervisorctl -c /home/karavanjow/supervisor/supervisor.conf restart metro4all:*
```

##Check if it works:

http://demo.nextgis.ru/metro4all/kzn

