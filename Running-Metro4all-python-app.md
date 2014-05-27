Steps to run Metro4all python application:

1. Change the current directory to your projects directory:

`cd <projects_directory>`

2. Create new python virtual environment for this project:

`virtualenv metro4all`

3. Change directory to created virtual environment:

`cd metro4all`

4. Pull metro4all project from github:

if you want to work with [SSH Keys](https://help.github.com/categories/56/articles):

`git pull git@github.com:nextgis/metro4all.git`

or simple https:

`git pull https://github.com/nextgis/metro4all.git`

5. Change directory to metro4all project:

`cd metro4all`

6. Install all dependencies for python application:

`../bin/python web/setup.py develop`

7. Insert your absolute path to templates folder [here](https://github.com/nextgis/metro4all/blob/master/web/backend.py#L12):

`bottle.TEMPLATE_PATH.insert(0, '<YOUR_PATH>')`

8. Run [bootle](http://bottlepy.org/docs/0.12/) application:

`../bin/python web/backend.py`

9. Open your favorite browser and type:

`http://localhost:8088/msk`