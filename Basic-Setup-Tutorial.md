I created a fresh Ubuntu droplet on digital ocean with the bottom-of-the-line specs - the lowest tier ($5 / month).  After ssh-ing into my droplet, I was able to completely setup the OSM History Server with the following commands.

````BASH
# clone the repo
git clone https://github.com/maxvonhippel/
cd OSMHistoryServer
# install dependencies
apt install python-pip
pip install virtualenv
pip install --upgrade pip
# start a virtualenv
virtualenv venv
source venv/bin/activate
# install more dependencies in venv
pip install django
pip install django-hstore
# required dependencies for osmium
sudo apt-get install cmake cmake-curses-gui make libexpat1-dev zlib1g-dev libbz2-dev
# optional dependencies for osmium
sudo apt-get install libsparsehash-dev libboost-dev libboost-program-options-dev libgdal-dev libgeos++-dev libproj-dev doxygen graphviz
sudo apt-get install libboost-all-dev
# install osmium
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
python setup.py build
# get other dependencies
pip install psycopg2
pip install pytz
pip install setuptools
pip install wheel
pip install python-dateutil
pip install django-debug-toolbar
pip install django-debug-panel
pip install johnny-cache
pip install django-cors-headers
pip install futures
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
pip install psycopg2
pip install django-extensions
cd ..
# make it so that all my history gets saved
export HISTCONTROL=ignoredups:erasedups 
shopt -s histappend
export PROMPT_COMMAND="${PROMPT_COMMAND:+$PROMPT_COMMAND$'\n'}history -a; history -c; history -r"
# to serve the client
pip install gunicorn
sudo systemctl stop apache2.service
sudo apt-get install nginx
````

You can learn more about swapfiles [here](http://stackoverflow.com/questions/24455238/lxml-installation-error-ubuntu-14-04-internal-compiler-error), and you can read about bash history [here](http://unix.stackexchange.com/a/1292/181623).

At this point I have everything I need installed, but my database is not yet set up or populated with data.  Luckily, I've done this before, so I can just [pg_dump](https://www.postgresql.org/docs/8.1/static/backup.html_ my old database and move it over.

````BASH
# on my already set up machine
pg_dump nepaldata > nepaldatabackup
````

Ok, so unfortunately this tutorial/article/thing will not cover how to set up and populate the database from scratch (though it's not all that difficult to do with our code, as you can see in the base commands).  That said, we will go through the setup with our backup file.  You can download our backup file [here](https://drive.google.com/file/d/0B6mkA2w0zVaeTTRNbzhYRERjVk0/view?usp=sharing) and follow along.