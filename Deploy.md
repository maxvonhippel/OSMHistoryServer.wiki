In order to deploy the server to the big bad world, you must do the following.
````BASH
# cd (whatever you named your project dir)
cd OSMHistoryServer
# source (whatever you named your virtual env)/bin/activate 
source venv/bin/activate
pip install uwsgi
````
You can see more setup information [here](http://uwsgi-docs.readthedocs.io/en/latest/tutorials/Django_and_nginx.html)

To run the server:
````BASH
uwsgi geodjango.ini
````

I still have zero clue how to use the views from an outside computer.  I'm working on it.