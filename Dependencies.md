##System Packages to install

* Python (2.7.12)
* pip (9.0.1)

##Python Packages to install with Pip

* Django (1.9)
* django-hstore (1.4.2)
* osmium (2.9.0)
* psycopg2 (2.6.2)
* pytz (2017.7)
* setuptools (28.8.0)
* wheel (0.30.0a0)

##If that doesn't do it for you ...

You may yet need any or all of the below:
 
1. [GEOS](https://docs.djangoproject.com/en/1.10/ref/contrib/gis/geos/) - Geometry Engine.
2. [PROJ.4](https://github.com/OSGeo/proj.4/wiki) - Cartography Projections Library.
3. [GDAL](https://docs.djangoproject.com/en/1.10/ref/contrib/gis/gdal/) - Geospatial Data Abstraction Library.
4. [PostGreSQL](http://postgresql.org/) - The World's Most Advanced Open-Source Database.
5. [PostGIS](http://postgis.net) - Spatial and Geographic objects for PostgreSQL.
6. [Python](https://www.python.org) - A Really Easy Programming Language.
7. [Pip](https://pip.readthedocs.io/en/stable/#) - A Package Manager for Python.
8. [Apache](https://www.apache.org) - [a violent street ruffian, originally in Paris](https://en.oxforddictionaries.com/definition/apache).  Just kidding.  An HTTP Server.
9. [Mod_wsgi](http://modwsgi.readthedocs.io/en/develop/) - Apache stuff for Python.
10. [Virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs/) - A sort of Python dependency quarantine tool, or something, I guess.
11. [bin-utils, KingChaos, psycopg2, etc](https://docs.djangoproject.com/en/1.10/ref/contrib/gis/install/) - A bunch of stuff that's explained better in the official docs than I'd be likely to manage here.
12. Probably some other garbage I don't even remember, I guess it'll become evident when your terminal yells at you that you're missing something.  Good luck.
13. I recommend additionally installing [Django-Extensions](https://github.com/django-extensions/django-extensions).  It has some super useful tools in it - most importantly for me, `shell_plus`, a Python interpreter for Django projects that lets you use your models and experiment without having to go to the trouble of importing stuff.

You will find that the dependencies have dependencies which have dependencies.  Racks on racks of dependencies.  For a full list of all the apps, packages, etc. expressly installed on a clean, shiny, brand-new Ubuntu virtual machine in order to make it run this code, see [fulldep.txt](https://github.com/maxvonhippel/OSMHistoryServer/blob/master/fulldep.txt) in the repo.