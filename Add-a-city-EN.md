## Prepare data

https://github.com/nextgis/metro4all/wiki/Prepare-Update-data

Push it to the repo

##Add city to backend

Edit:

https://github.com/nextgis/metro4all/blob/master/web/backend.py

Add 3-letter code to <code>cities</code>:

```python
cities = ['msk','spb','waw','min','kzn','ekb','niz','ams','lau']
```

Add city section to <code>config</code>:

```python
...
'lau': dict(
            mainmap=dict(center=[46.5218,6.6327], zoom=13),
            city='lau',
            route_css_class='city-9'
)
...
```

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
`[metro4all_search name="Warsaw" city="waw" language="pl" center="52.233333, 21.016667" route_css_class="city-3" from="From" to="To" zoom_to="Zoom to" choose_entr="Choose entrance on the map" choose_exit="Choose exit on the map" limitations="Limitations" profile_man="I am walking" profile_wheelchair="I am on a wheelchair" profile_trolley="I am with a stroller" route="Route"]`

##Add page translations

Russian:
`[metro4all_search name="Варшава" city="waw" language="ru" center="52.233333, 21.016667" route_css_class="city-3" from="Откуда" to="Куда" zoom_to="Показать выбранное" choose_entr="Выбрать вход на карте" choose_exit="Выбрать выход на карте" limitations="Ограничения" profile_man="Я просто иду" profile_wheelchair="Я в кресле-коляске" profile_trolley="Я с детской коляской" route="Маршрут"]`

Polish:
`[metro4all_search name="Warszawa" city="waw" language="pl" center="52.233333, 21.016667" route_css_class="city-3" from="Stacja początkowa" to="Stacja końcowa" zoom_to => "Zoom to" choose_entr="Wybierz stację początkową" choose_exit="Wybierz stację końcową" limitations="Ograniczenia" profile_man="Pieszy" profile_wheelchair="Jestem na wózku inwalidzkim" profile_trolley="Jestem z wózkiem dziecięcym" route="Trasa"]`

Belarussian:
[metro4all_search name="Варшава" city="waw" language="by" center="52.22, 21.01" zoom="11" route_css_class="city-3" from="Адкуль" to="Куды" zoom_to="Павялічыць да" choose_entr="Выбраць уваход на карце" choose_exit="Выбраць выхад на карце" limitations="Абмежаванні" profile_man="Без абмежаванняў" profile_wheelchair="Я на калясцы" profile_trolley="Я з дзіцячай каляскай" route="Маршрут"]

##Add link to menu, etc.

1) For Menu: 
- Go to Menu
- Choose menu "topservice-en" and add a new page
- Do the same with topservice, topservice-pl, topservice-by

2) For Apps page:
- Create a new article:
Name: "Find Accessible Route in Warsaw"
Text: `<a href="/waw/">in Warsaw</a>`
Type: Link
Heading: Apps, Find Route
- Add Russian, Polish and Belarussian translations

3) For side button:
- Go to Widgets
- Add to the first widget in Main sidebar: `<li><a href="/ru/waw/">в Варшаве</a></li>`
- Go to WPML-plugin and update the widget translation into English, Polish and Belarussian

4) For footer:
- Go to Widgets
- Add to the widget in Right-Footer sidebar: `<li><a href="/ru/waw/">Варшава</a></li>`
- Go to WPML-plugin and update the widget translation into English, Polish and Belarussian.

5) For Analytics page:
- Create a new article:
Name: "Layouts for all Warsaw Metro Stations"
Text: `<a href="https://github.com/nextgis/metro4all/tree/master/data/waw/schemes" target="_blank">Layouts for all Warsaw Metro Stations</a>`
Type: Link
Heading: Analytics, Layouts
- Add Russian, Polish and Belarussian translations


