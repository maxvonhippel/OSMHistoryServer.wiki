##System Packages to install

* Python (2.7.12)
* pip (9.0.1)

##Python Packages to install with Pip

Note that the versions are just to clarify on what versions the code is known to work.  Newer versions are certainly more than likely to still work, and if something breaks, we will work to fix it.

* Django (1.9)
* django-hstore (1.4.2)
* osmium (2.9.0)
* psycopg2 (2.6.2)
* pytz (2017.7)
* setuptools (28.8.0)
* wheel (0.30.0a0)
* python-dateutil (2.6.0)
* django-debug-toolbar (1.6)
* django-debug-panel (0.7.2) - works with [Chrome plugin](https://chrome.google.com/webstore/detail/django-debug-panel/nbiajhhibgfgkjegbnflpdccejocmbbn)
* johnny-cache (1.4)
* django-cors-headers (1.3.1)
* futures (3.0.5)
* gunicorn (19.6.0)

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
14. [NGINX](http://nginx.org/) for the server.

You will find that the dependencies have dependencies which have dependencies.  Racks on racks of dependencies.  For a full list of all the apps, packages, etc. expressly installed on a clean, shiny, brand-new Ubuntu virtual machine in order to make it run this code, see [fulldep.txt](https://github.com/maxvonhippel/OSMHistoryServer/blob/master/fulldep.txt) in the repo.

I used a bunch of online tutorials to get started. Here are the ones I found most helpful.

1. [Official Model API](https://docs.djangoproject.com/en/1.10/ref/contrib/gis/model-api/)
2. [Official GeoDjango Installation docs](https://docs.djangoproject.com/en/1.10/ref/contrib/gis/install/)
3. [A Guide to Testing in Django](http://toastdriven.com/blog/2011/apr/10/guide-to-testing-in-django/)
4. [Introduction to PostGIS](http://www.bostongis.com/?content_name=postgis_tut01)
5. [Howto install Postgresql and PostGIS on Ubuntu Trusty 14.04 with secure tunnel for connections](http://www.saintsjd.com/2014/08/13/howto-install-postgis-on-ubuntu-trusty.html)

A few tips:

1. You need to enable all the extensions for the GIS stuff and the extension for `hstore` in PSQL.
2. Either put your `virtualenv` in the directory of your Django project, or put both in a folder which contains nothing else, so you don't accidentally delete your `virtualenv` later on as I may have done.

Check out the [basic setup tutorial](https://github.com/maxvonhippel/OSMHistoryServer/wiki/Basic-Setup-Tutorial) for more.