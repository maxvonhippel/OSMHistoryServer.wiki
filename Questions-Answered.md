Building this project required answering a huge amount of questions. Here is a list of questions, and instructions for where in the code to find the answers.  For any answers in python, we presume the following imports:

````PYTHON
from django.shortcuts import render
import sys
import json
from django.http import HttpResponse
from django_hstore import hstore
from django_hstore.hstore import DictionaryField
from django.contrib.gis.geos import Point, Polygon
from osmhistorynepal.models import Member, Feature # your appname.models, and your model names, here
from django.db.models import Count, Q, IntegerField, Sum, Case, When, Prefetch
from datetime import datetime, timedelta
from dateutil.relativedelta import relativedelta
import dateutil.parser
from django.utils import timezone
from django.db import connection
import time
import pytz
from collections import Counter

import simplejson
import subprocess
import re
````

###I'm getting errors about submodules, libraries, and other imports and other random stuff for libraries I'm fairly sure I correctly installed and which worked previously.  What do I do?

1) Make sure you are using the correct python.  If you installed the tools or whatever with pip3, then run Django stuff with python3.

````BASH
python3 manage.py runserver or shell_plus or some-base-command or whatever
````

2) Make sure you've entered your `virtualenv`.

````BASH
source venv/bin/activate
````

###How do I write REGEX's for my urls.py?

No problemo, homie.  Check out [REGEXR](http://regexr.com/).  Probably my favorite free tool of any sort I've discovered in the last 3 months.

###I want a debug tool I can use for timing stuff and printing things.

Dude, no way.  I wrote just that!

````PYTHON
# ---------------------------------- DIFF FOR TIMESTAMPS
# http://stackoverflow.com/a/37471918/1586231
# used by the debug_tool
def diff(t_a, t_b):
    t_diff = relativedelta(t_a, t_b)
    return '{h}h {m}m {s}s {ss}ms'.format(h=t_diff.hours, m=t_diff.minutes, s=t_diff.seconds, ss=t_diff.microseconds)

# ---------------------------------- SIMPLE DEBUG TOOL
class debug_tool:
    # initialize a new debug tool
    def __init__(self):
        self.prints = 0
        self.start = datetime.now()
        self.last = self.start
        printstatement = "debug tool instantiated: {:%Y-%m-%d %H:%M:%S.%f}".format(self.start)
        print(printstatement)
    # print the current timestamp, the number of prints done from debug, and a message
    def deprint(self, msg):
        self.prints += 1
        now = datetime.now()
        printstatement = "{:%Y-%m-%d %H:%M:%S.%f}".format(now)
        printstatement += "\nelapsed since last: " + diff(self.last, now) + "\n"
        printstatement += " ->> Debug statement #" + str(self.prints) + "\noutput:\n" + msg + "\n"
        print(printstatement)
        self.last = now
    # print the number of prints from debug, and a message
    def deend(self):
        now = datetime.now()
        printstatement = "{:%Y-%m-%d %H:%M:%S.%f} --> ".format(now)
        printstatement += str(self.prints) + " statements printed, " + diff(self.start, now) + " seconds elapsed since function start"
        self.last = now
        print(printstatement)
````

###How do execute SQL in Bash in Python, while avoiding SQL injections?

Wow!  What a specific question!  It's almost like I did that really unusual and hyper specific thing, and then formatted it as a question after I happened to have found the answer!

````PYTHON
# do stuff
day = "2015-03-02" # or whatever
# turn it into a date in python
d = pytz.timezone('Asia/Taipei').localize(dateutil.parser.parse(day))
# create the command to be executed
q = """psql nepaldata -c "\COPY ( SELECT a.feature_id, AVG(ST_X(a.point::geometry)),"""
q += """ AVG(ST_Y(a.point::geometry)), array_agg(a.user || ':' || a.timestamp::date)"""
q += """ FROM osmhistorynepal_feature a WHERE a.feature_type='node' AND a.timestamp::date="""
# create the timestamp for psql
b = d.strftime('%Y-%m-%d')
# verify for security that this is indeed a good looking timestamp
pattern = re.compile("([0-9]{4}-[0-9]{2}-[0-9]{2}){1}")
if not pattern.match(b):
    return HttpResponse("null")
# if we made it this far, then our string appears to be safe
q += "'" + b + "'"
q += """ GROUP BY a.feature_id, a.feature_type ) TO STDOUT WITH CSV DELIMITER ','" """
# execute on the command line
output,error  = subprocess.Popen(q, universal_newlines=True, shell=True, \
    stdout=subprocess.PIPE, stderr=subprocess.PIPE).communicate()
# log the errors
print("just executed day_view, here are (any) errors which arose: ", error)
# return the response
ret = HttpResponse(output)
ret['Access-Control-Allow-Origin'] = 'http://139.59.37.112'
return ret
# or print(ret) or whatever it is you want to do with ret
````

###How do I just get a raw list of values using RAW SQL in Django?

````PYTHON
# connect to the database
c = connection.cursor()
# write our query
query = 'SELECT DISTINCT a.user FROM osmhistorynepal_feature a ORDER BY a.user ASC'
# execute it
c.execute(query)
# get the results
arr = c.fetchall()
for p in arr: # do whatever you want
````

###How do I take a time range string in the format YYYY-MM-DDTHH:MM:SS+ZZ,YYYY-MM-DDTHH:MM:SS+ZZ and turn it into meaningful python data?  (Or in the format YYYY-MM-DD,YYYY-MM-DD)

````PYTHON
sstart,send = timerange.split(",")
# whatever timezone you want, if you're not working with data with the +ZZ in it
start = pytz.timezone('Asia/Taipei').localize(dateutil.parser.parse(sstart))
end = pytz.timezone('Asia/Taipei').localize(dateutil.parser.parse(send))
````

###What does a good aggregate query in Django look like?

How about this.

````PYTHON
nstat = {}
    # cound the buildings, roads, schools, and hospitals
    nstat = Feature.geoobjects.values('feature_type','feature_id').aggregate( \
        Building = Sum(Case(When(tags__contains=['building'], then = 1), \
        default = 0, \
        output_field = IntegerField())), \
        Roads = Sum(Case(When((Q(tags__contains={'bridge':'yes'}) | Q(tags__contains={'tunnel':'yes'}) | \
        Q(tags__contains=['highway']) | Q(tags__contains=['tracktype'])), then = 1), \
        default = 0, \
        output_field = IntegerField())), \
        Education = Sum(Case(When((Q(tags__contains=['school']) | Q(tags__contains=['college']) | \
        Q(tags__contains=['university']) | Q(tags__contains=['kindergarten']) | \
        Q(tags__contains=['music_school'])), then = 1), \
        default = 0, \
        output_field = IntegerField())), \
        Health = Sum(Case(When((Q(tags__contains=['hospital']) | Q(tags__contains=['health']) | \
        Q(tags__contains=['clinic']) | Q(tags__contains=['dentist']) | Q(tags__contains=['medical']) | \
        Q(tags__contains=['surgery'])), then = 1),
        default = 0,
        output_field = IntegerField())) )
# count the distinct mappers
nstat['Mappers'] = Feature.geoobjects.values('uid').distinct().count()
# wrap it up in a json format and return it
b = HttpResponse(simplejson.dumps(nstat))
# add headers
b['mimetype'] = 'application/json'
# add the host ip so we can share with CORS
b['Access-Control-Allow-Origin'] = 'http://139.59.37.112'
# return it
return b
````

This returns:

````JSON
{"Education": 1, "Health": 9, "Building": 22560,"Mappers": 9465, "Roads": 2512}
````

Or check out the `selection_statistics_view()` in [views.py](https://github.com/maxvonhippel/OSMHistoryServer/blob/master/osmhistorynepal/views.py) for an even more hardcore example of aggregation.

###How do I set up a base command?

Good question.  Stumped me for a while.  Here you go.

1) `cd` into your project directory.

2) `cd` into the app directory.

3)  Create the following directories and empty files in your app directory.

````
management
----|  __init__.py 
----|  commands
----|----| __init__.py
----|----| your-command-name.py
````

You can see an example of how to write a base command [here](https://github.com/maxvonhippel/OSMHistoryServer/blob/master/osmhistorynepal/management/commands/import.py).

4) Go into your settings.py and add the base command to the INSTALLED_APPS list.

5) Fairly certain you might have to `collectstatic` again, and then you should be good to go.