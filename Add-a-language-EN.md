1. Create ![translation files](https://github.com/nextgis/metro4all/wiki/Translation-files-EN) and push them to the repo

2. Add language to $config['languages'] at https://github.com/nextgis/metro4all/blob/master/frontend/conf/Config.php
  * title - city name
  * lat - latitude
  * lon - longitude
  * route_css_class - css class including link to city metro logo

3. git pull on the server

4. restart the service