### Integration with MyWay

Moscow only yet.

* add a bar to choose end point in the city
* добавление информации по маршруту на выходе (API или закачиваем базу данных для использования оффлайн?)
* add route information in the city (API, Denis)
* merge main screen and routing screen

### Consistent isolation of accessibility layer - done

* break all schemes into more layers to allow switching off all the numbers
* do not show route summary and barriers info if access-mode is turned off

### Crowdsourcing

What: allow users to send bug reports for station plans, route, map (?)

- server-side engine to accept bug-reports
- web frontend to show available reports (active, closed) as a table
- functionality to send report card from mobile including: point of the plan (map?), photo, text

### Selecting exits-entrances via station plans - done

What: in addition to selecting exits on the map allow user to select them on the plan

### Timings

- time in seconds between stations (from metrocell data)
- total time on the route

### Scheme representation

What: In addition to possibility to choose stations from the list add possibility to choose stations on the map (branch bishop)

- alternative activity with the map of the city overlaid with metro scheme
- allow choosing start or end station from map activity (+ allow switching to exit map, station plan)
- allow routing for stations only (no exits)
- show calculated route on city map
- do something about parallel lines

### Accessibility profiles

branch incluhack
- introduce 3 access profiles: wheel-chair, elderly, stroller
- check for list of barriers for a particular profile (lists are different)
- highligh inaccessible route parts