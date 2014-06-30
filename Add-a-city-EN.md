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

##Add English page to the website

Example:

Name: Warsaw

Short URL: ../waw/

Template: Search

Parent page: none

Order: 0

Text:
`[metro4all_search name="Warsaw" city="waw" language="pl" center="52.233333, 21.016667" route_css_class="city-3" from="From" to="To" zoom_to="Zoom to" choose_entr="Choose entrance on the map" choose_exit="Choose exit on the map" limitations="Limitations" profile_man="I am walking" profile_wheelchair="I am on a wheelchair" profile_trolley="I am with a cart" route="Route"]`

##Add page translations

Russian:
`[metro4all_search name="Варшава" city="waw" language="ru" center="52.233333, 21.016667" route_css_class="city-3" from="Откуда" to="Куда" zoom_to="Показать выбранное" choose_entr="Выбрать вход на карте" choose_exit="Выбрать выход на карте" limitations="Ограничения" profile_man="Я просто иду" profile_wheelchair="Я на коляске" profile_trolley="Я с тележкой" route="Маршрут"]`

Polish:
`[metro4all_search name="Warszawa" city="waw" language="pl" center="52.233333, 21.016667" route_css_class="city-3" from="Stacja początkowa" to="Stacja końcowa" zoom_to => "Zoom to" choose_entr="Wybierz stację początkową" choose_exit="Wybierz stację końcową" limitations="Ograniczenia" profile_man="Pieszy" profile_wheelchair="Poruszam się na wózku inwalidzkim" profile_trolley="Prowadzę wózek / torbę" route="Trasa"]`

##Add link to menu, etc.

1) For Menu: 
- Go to Menu
- Choose menu "topservice-en" and add a new page
- Do the same with topservice, topservice-pl

2) For Apps page:
- Create a new article:
Name: "Find Accessible Route in Warsaw"
Text: `<a href="/waw/">in Warsaw</a>`
Type: Link
Heading: Apps, Find Route
- Add Russian and Polish translations

3) For side button:
- Go to Widgets
- Add to the first widget in Main sidebar: `<li><a href="/ru/waw/">в Варшаве</a></li>`
- Go to WPML-plugin and update the widget translation into English and Polish

4) For footer:
- Go to Widgets
- Add to the widget in Right-Footer sidebar: `<li><a href="/ru/waw/">Варшаве</a></li>`
- Go to WPML-plugin and update the widget translation into English and Polish



