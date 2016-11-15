Once you've set up the database, you should be able to parse any `osh.pbf` or `osm.pbf` file to your database by executing the following:
````BASH
python manage.py import path-to-pbf/pbf-file start-date path-to-poly-file
````
For example, in my case, I could import all of the data from the planet history dump which falls within the border of Nepal like this:
````BASH
python manage.py populate nepal.osh.pbf 2014-12-22-03:48:01 /media/sf_SharedFolderVM/nepal.poly.txt
````
You can find poly files on GeoFabrik.  For example, the Nepal .poly is [here](http://download.geofabrik.de/asia/nepal.html).

The poly files can end in .poly or .poly.txt, it doesn't matter.