**Here's steps for running metro4all python application:**<br />
<br />
1. Change the current directory to your projects directory:<br />
`cd <projects_directory>`<br />
<br />
2. Create new python virtual environment for this project:<br/>
`virtualenv metro4all`<br/>
<br />
3. Change directory to created virtual environment:<br/>
`cd metro4all`<br/>
<br />
4. Pull metro4all project from github:<br/>
if you want to work with [SSH Keys](https://help.github.com/categories/56/articles):<br/>
`git pull git@github.com:nextgis/metro4all.git`<br/>
or simple https:<br/>
`git pull https://github.com/nextgis/metro4all.git`<br/>
<br />
5. Change directory to metro4all project:<br />
`cd metroaccess`<br />
<br />
6. Install all dependencies for python application:<br />
`../bin/python web/setup.py develop`<br />
<br />
6. Insert your absolute path to templates folder [here](https://github.com/nextgis/metro4all/blob/master/web/backend.py#L12):<br />
`bottle.TEMPLATE_PATH.insert(0, '<YOUR_PATH>')`<br />
<br />
7. Run [bootle](http://bottlepy.org/docs/0.12/) application:<br />
`../bin/python web/backend.py`<br />
<br />
8. Open your favorite browser and type:<br />
`http://localhost:8088/msk`<br/>