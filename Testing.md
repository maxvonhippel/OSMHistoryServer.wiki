##Views Testing

The Views in views.py define the client-server interactions with the PostgreSQL database through Django.  Testing these with a browser can be tedious - I've had issues with caching, timing out, and other such bugs.  Certainly unit testing is a good idea, and Django has at least one solid library made just for that.  But for just testing and debugging JSON responses to HTTP requests, I've found the Python request library to be the most convenient solution.

````BASH
pip install requests
python manage.py shell_plus
````
````PYTHON
>>> import requests
>>> url = 'http://localhost:8000/jsonselection/2000-01-01T01:01:01+05:45,2015-01-01T01:01:01+05:45/80/27/84/29/Max/'
>>> # or whatever your url scheme is, as defined in urls.py
>>> r = requests.get(url)
# wait a while
>>> print(r.text)
{ ( whatever the json response is ) }
````