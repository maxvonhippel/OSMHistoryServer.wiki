I created a fresh Ubuntu droplet on digital ocean with the bottom-of-the-line specs - the lowest tier ($5 / month).  After ssh-ing into my droplet, I was able to completely setup the OSM History Server with the following commands.

##Installing Dependencies & Project

````BASH
# clone the repo
git clone https://github.com/maxvonhippel/
cd OSMHistoryServer
# install dependencies
apt install python3-pip
pip3 install virtualenv
pip3 install --upgrade pip
# start a virtualenv
virtualenv venv
source venv/bin/activate
# install more dependencies in venv
pip3 install Django==1.9 # 1.10 not yet stable
pip3 install django-hstore
pip3 install psycopg2
# required dependencies for osmium
sudo apt-get install cmake cmake-curses-gui make libexpat1-dev zlib1g-dev libbz2-dev
# optional dependencies for osmium
sudo apt-get install libsparsehash-dev libboost-dev libboost-program-options-dev libgdal-dev libgeos++-dev libproj-dev doxygen graphviz
sudo apt-get install libboost-all-dev
# install osmium
# I don't remember if this install worked or not, but it doesn't really matter
sudo apt-get install libosmium-dev
cd ..
sudo apt-get install libboost-python-dev
mkdir libs && cd libs
git clone https://github.com/osmcode/pyosmium.git
git clone https://github.com/osmcode/libosmium.git
# this stuff was probably not necessary, but I got a bit stuck
sudo apt-get install python3.3
sudo apt-get update
apt-get install libxml2-dev libxslt1-dev python-dev
sudo apt-get install -y libxml2-dev libxslt1-dev zlib1g-dev
sudo apt-get install build-essential autoconf libtool pkg-config python-opengl python-imaging python-pyrex python-pyside.qtopengl idle-python2.7 qt4-dev-tools qt4-designer libqtgui4 libqtcore4 libqt4-xml libqt4-test libqt4-script libqt4-network libqt4-dbus python-qt4 python-qt4-gl libgle3 python-dev
sudo easy_install greenlet
sudo easy_install gevent
sudo apt-get install gcc
# then I realized I could use a swapfile
sudo dd if=/dev/zero of=/swapfile bs=2048 count=1048576
sudo mkswap /swapfile
sudo swapon /swapfile
# finally build pyosmium
python3 setup.py build
# if ^that^ doesn't work try with python instead of python3
# get other dependencies
pip3 install psycopg2
pip3 install pytz
pip3 install setuptools
pip3 install wheel
pip3 install python-dateutil
pip3 install django-debug-toolbar
pip3 install django-debug-panel
pip3 install johnny-cache
pip3 install django-cors-headers
pip3 install futures
# get dependencies for database
sudo apt-get install binutils libproj-dev gdal-bin
# GEOS
cd .. && wget http://download.osgeo.org/geos/geos-3.4.2.tar.bz2
tar xjf geos-3.4.2.tar.bz2 && cd geos-3.4.2
./configure
make
sudo make install && cd ..
# PROJ4
wget http://download.osgeo.org/proj/proj-4.9.1.tar.gz
wget http://download.osgeo.org/proj/proj-datumgrid-1.5.tar.gz
tar xzf proj-4.9.1.tar.gz
cd proj-4.9.1/nad
tar xzf ../../proj-datumgrid-1.5.tar.gz
cd ..
./configure
make
sudo make install && cd ..
# GDAL
wget http://download.osgeo.org/gdal/2.1.2/gdal-2.1.2.tar.gz
tar -xzvf gdal-2.1.2.tar.gz
cd gdal-2.1.2
./configure
make
sudo make install && cd ..
# apparently needed a newer PROJ 4, probably should just do this in the first place
wget http://download.osgeo.org/proj/proj-4.9.3.tar.gz
tar -xzvf proj-4.9.3.tar.gz
cd proj-4.9.3
./configure
make
sudo make install && cd ..
# get database apps
sudo apt-get install -y postgresql postgresql-contrib
sudo apt-get install postgis
# get server stuff
sudo apt-get install apache2
sudo apt-get install php
sudo apt-get install libapache2-mod-php php-mcrypt
wget https://github.com/GrahamDumpleton/mod_wsgi/archive/4.5.7.tar.gz
tar xvfz 4.5.7.tar.gz
cd mod_wsgi-4.5.7
sudo apt-get install httpd-devel
sudo apt-get install apache2-dev
./configure
make
sudo make install
cd ..
# other useful tools
pip3 install django-extensions
cd ..
# make it so that all my history gets saved
export HISTCONTROL=ignoredups:erasedups 
shopt -s histappend
export PROMPT_COMMAND="${PROMPT_COMMAND:+$PROMPT_COMMAND$'\n'}history -a; history -c; history -r"
# to serve the client
pip3 install gunicorn
sudo systemctl stop apache2.service
sudo apt-get install nginx
````

You can learn more about swapfiles [here](http://stackoverflow.com/questions/24455238/lxml-installation-error-ubuntu-14-04-internal-compiler-error), and you can read about bash history [here](http://unix.stackexchange.com/a/1292/181623).

##Starting Database

At this point I have everything I need installed, but my database is not yet set up or populated with data.  Luckily, I've done this before, so I can just [pg_dump](https://www.postgresql.org/docs/8.1/static/backup.html_ my old database and move it over.  You can get my dump file [here](https://drive.google.com/open?id=0B6mkA2w0zVaeTTRNbzhYRERjVk0) and follow along.  It contains all the nodes and a few of the ways, with full history data, from Nepal up until early November 2016.

````BASH
# on my already set up machine
pg_dump nepaldata > nepaldatabackup
# load it to google drive so I can share it with you, then sftp it into my droplet
sftp root@<droplet ip> # use ssh key or password
put nepaldatabackup
# quit terminal
````

Now I ssh into my droplet

````BASH
# use ssh key or password
ssh root@<droplet ip>
# share nepaldatabackup file with postgres user, etc
mkdir /shared
sudo chmod a+w /shared
mv nepaldatabackup /shared/nepaldatabackup
# get / update dependencies which apparently were not up to snuff :/
cd libs
sudo apt-get install postgresql-server-dev-9.5 # or whatever version
# update geos, change to newest version, only if you're not already on it
wget http://download.osgeo.org/geos/geos-3.6.0.tar.bz2
bzip2 -d geos-3.6.0.tar.bz2
tar -xvf geos-3.6.0.tar
cd geos-3.6.0
./configure
make
make check
# if the test fails somehow, you should probably fix whatever is broken
sudo make install
cd ..
# postGIS package is broken, so we have to re-compile from source
# learned this the hard way when CREATE EXTENSION postgis failed 
wget http://download.osgeo.org/postgis/source/postgis-2.3.1.tar.gz
tar xvzf postgis-2.3.1.tar.gz 
cd postgis-2.3.1 
./configure 
make 
sudo make install
# get pgrouting
sudo apt-get install libcgal-dev
apt-get install python-sphinx
cd ..
git clone git://github.com/pgRouting/pgrouting.git pgrouting
cd pgrouting
mkdir build
cd build
cmake  ..
# make could take a little while
make
sudo make install
# configure db
systemctl restart postgresql
sudo ldconfig -v
su - postgres
psql
# GIS extensions
CREATE EXTENSION postgis;
CREATE EXTENSION postgis_topology;
CREATE EXTENSION pgrouting;
\q
createdb nepaldata;
psql nepaldata < /shared/nepaldatabackup
# wait a really long time and hold your breath
# you may have to upgrade to the second, $10/month tier in order to not run out of memory
# if so, you can just downgrade as soon as you are done backing up the database
````

You should get a lot of stuff that looks like this:

![](http://i.imgur.com/zEbWFO9.png)

##Making Sure It All Worked

Ok, so when that finishes, while still in the postgres user, let's connect to our database and make sure it's all gucci.

````BASH
psql
\connect nepaldata;
\dt+
````

You should see this:

````BASH
                                    List of relations
  Schema  |              Name               | Type  |  Owner   |    Size    | Description 
----------+---------------------------------+-------+----------+------------+-------------
 public   | auth_group                      | table | kll      | 0 bytes    | 
 public   | auth_group_permissions          | table | kll      | 0 bytes    | 
 public   | auth_permission                 | table | kll      | 8192 bytes | 
 public   | auth_user                       | table | kll      | 8192 bytes | 
 public   | auth_user_groups                | table | kll      | 0 bytes    | 
 public   | auth_user_user_permissions      | table | kll      | 0 bytes    | 
 public   | django_admin_log                | table | kll      | 8192 bytes | 
 public   | django_content_type             | table | kll      | 8192 bytes | 
 public   | django_migrations               | table | kll      | 16 kB      | 
 public   | django_session                  | table | kll      | 8192 bytes | 
 public   | osmhistorynepal_feature         | table | kll      | 2557 MB    | 
 public   | osmhistorynepal_feature_members | table | kll      | 3136 kB    | 
 public   | osmhistorynepal_member          | table | kll      | 3696 kB    | 
 public   | spatial_ref_sys                 | table | postgres | 4360 kB    | 
 topology | layer                           | table | postgres | 8192 bytes | 
 topology | topology                        | table | postgres | 8192 bytes | 
(16 rows)
````

Now let's make sure everything looks OK inside the tables.

````BASH
SELECT * FROM osmhistorynepal_feature LIMIT 1;
````

You should see something like this:

````BASH
 id | feature_id | version | changeset | uid  |   user    |                       point                        |       timestamp        |                                                                                    tags                                                                                    | feature_type 
----+------------+---------+-----------+------+-----------+----------------------------------------------------+------------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------+--------------
  1 |   26609018 |       1 |    238703 | 1399 | Gagravarr | 0101000020E6100000FC935396FC56554056B6B4BF58B23B40 | 2007-03-18 17:39:54+00 | "iata"=>"KTM", "icao"=>"VNKT", "name"=>"Tribhuvan", "type"=>"civil", "is_in"=>"Kathmandu,,Nepal", "place"=>"airport", "source"=>"Gagravarr_Airports", "aeroway"=>"airport" | node
(1 row)
````

Now let's make sure our Django is working.  Switch to root user and cd to root directory.

````BASH
cd OSMHistoryServer
python3 manage.py shell_plus
````

You should now see something like this:

````BASH
# Shell Plus Model Imports
from corsheaders.models import CorsModel
from django.contrib.admin.models import LogEntry
from django.contrib.auth.models import Group, Permission, User
from django.contrib.contenttypes.models import ContentType
from django.contrib.sessions.models import Session
from osmhistorynepal.models import Feature, Member
# Shell Plus Django Imports
from django.utils import timezone
from django.db.models import Avg, Case, Count, F, Max, Min, Prefetch, Q, Sum, When
from django.core.urlresolvers import reverse
from django.db import transaction
from django.core.cache import cache
from django.conf import settings
Python 3.5.2 (default, Nov 17 2016, 17:05:23) 
[GCC 5.4.0 20160609] on linux
Type "help", "copyright", "credits" or "license" for more information.
(InteractiveConsole)
>>> 
````

Try the following:

````BASH
su - postgres
psql
\connect nepaldata
GRANT ALL ON ALL TABLES IN SCHEMA public to root;
GRANT ALL ON ALL SEQUENCES IN SCHEMA public to root;
GRANT ALL ON ALL FUNCTIONS IN SCHEMA public to root;
\q
su - root
cd OSMHistoryServer
source venv/bin/activate
python3 manage.py check
python3 manage.py migrate
python3 manage.py makemigrations
````

When you run make migrations, you should get:

````BASH
No changes detected
````

Now let's make sure it worked!

````BASH
python3 manage.py shell_plus
Feature.geoobjects.filter(version__gte=2).values('uid')[:2]
````

This should print:

````BASH
[{'uid': '10927'}, {'uid': '17497'}]
````

Bravo!  We're ready to roll!

##Deploying The Server To The Big Bad Internet

````BASH
python3 manage.py collectstatic
mkdir geodjango/static/dailydata
# answer yes when prompted
# now let's test that it works
python3 manage.py runserver 0.0.0.0:8080
````

Now on your local machine, open a web browser and navigate to:

> http://the ip of your droplet that you are ssh-ing into:8080/jsoncountry/

And you should see:

> {"Health": 9, "Roads": 2512, "Mappers": 9465, "Education": 1, "Building": 22560}

````BASH
# control-c to stop server
apt install aptitude
aptitude update
aptitude -y upgrade
sudo ln -s nginx.conf /etc/nginx/sites-enabled/geodjango
sudo nginx -t
# any errors?  if not ...
sudo systemctl restart nginx
sudo ufw allow 'Nginx Full'
pip3 install -I gunicorn
sudo -E gunicorn geodjango.wsgi:application -b 127.0.0.1:8001
````

And verify that it's working again.

> http://the ip of your droplet that you are ssh-ing into:8080/jsoncountry/

Now to run the server with the client, follow the instructions [here](https://github.com/maxvonhippel/NepalOSMHistory/wiki/Running-With-Server).