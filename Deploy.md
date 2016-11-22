In order to deploy the server to the big bad world, you must do the following.
````BASH
# cd (whatever you named your project dir)
cd OSMHistoryServer
# source (whatever you named your virtual env)/bin/activate 
source venv/bin/activate
# aptitude stuff is not strictly necessary but may be a good idea
sudo aptitude update
sudo aptitude upgrade
# aptitude: type Y to say yes when prompted.  Can take a while.
# now we get gunicorn for our public http server: http://gunicorn.org
pip install gunicorn
pip install setproctitle
sudo chmod u+x gunicorn_start
venv/bin/gunicorn_start
````
You can see more setup information [here](http://michal.karzynski.pl/blog/2013/06/09/django-nginx-gunicorn-virtualenv-supervisor/)

To use the script and start the server, from the project dir:
````BASH
./gunicorn_start.sh
````