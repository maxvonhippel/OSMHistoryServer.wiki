To begin with, you should be able to run your server so that it is accessible from the machine that is running it like this:

````BASH
# cd (whatever you named your project dir)
python manage.py runserver
````
And then access it over any web browser on the same machine

> http://127.0.0.1:8000/usernames

... etc.

In order to deploy the server to the big bad world, you must do the following.

````BASH
# cd (whatever you named your project dir)
cd OSMHistoryServer
# source (whatever you named your virtual env)/bin/activate 
source venv/bin/activate
pip install gunicorn
sudo -s
nginx=stable # use nginx=development for latest development version
add-apt-repository ppa:nginx/$nginx
apt-get update
apt-get install nginx
source venv/bin/activate
sudo ufw allow 8000
````

See more [here](https://gist.github.com/Atem18/4696071).  

Now, if you are running your server from inside a virtual machine, you need to change its network settings to bridged.  See more [here](http://www.howtogeek.com/122641/how-to-forward-ports-to-a-virtual-machine-and-use-it-as-a-server/).  You will probably also have to configure a port in the host firewall settings: [Windows 10](https://msdn.microsoft.com/en-us/library/ms175043.aspx), [mac OS](http://www.macworld.co.uk/how-to/mac-software/how-open-specific-ports-in-os-x-1010-firewall-3616405/).

You should now be able to run the server so that it is locally accessible to any other machines on the same LAN like this:

````BASH
# at this point you are probably in the root of your virtualenv, so switch to the user you started with, e.g.:
su kll
# cd (whatever you named your project dir)
# then go back into the virtual env
source venv/bin/activate # (or whatever-you-named-yourse/bin/activate)
hostname -I # returns your local ip, e.g. 192.168.1.25
gunicorn geodjango.wsgi -b 0.0.0.0:8000
# OR,
python manage.py runserver 0.0.0.0:8000 # but this is less interesting because we plan to use gunicorn 
````

Then on another machine on the same network, open a web browser and navigate to the ip around in `hostname -I` (in this case we use the example of 192.168.1.25).

> http://192.168.1.25:8080/usernames # https will not work

We need a domain name so we can serve the internet.  More on that is documented [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean).  Let's assume we have the domain name (www.) *yourdomain.tld*.  To get and set up a domain name, go [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean).

To find hostname:
````BASH
hostname
````
To find domain name:
````BASH
dnsdomainname
````
More [here](https://www.cyberciti.biz/faq/find-my-linux-machine-name/).

Next we need to edit nginx.conf.  Open the file (it's in the main project directory) and edit it to use your local ip and project paths (for `location /static/` and `location /`, where in the examples kll is the user and geodjango is the project name).

More information on this file can be found [here](https://gist.github.com/Atem18/4696071).

Next,
````BASH
# cd (whatever you named your project dir)
sudo mv nginx.conf /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/geodjango /etc/nginx/sites-enabled
sudo nginx -t # test the conf file
sudo systemctl restart nginx
sudo ufw allow 'Nginx Full'
````

... and you're good to go!  The server should now be available to the entire internet.  For example, 

> http://www.yourdomain.com/usernames

... should return the http object with the Javascript variable containing all the usernames in the database.

Complete citations: [1](https://gist.github.com/Atem18/4696071), [2](https://github.com/DigitalOcean-User-Projects/Articles-and-Tutorials/blob/master/set_hostname_fqdn_on_ubuntu_centos.md), [3](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean), [4](https://github.com/sosedoff/pgweb/wiki/Usage), [5](https://github.com/KathmanduLivingLabs/ifrc-map-serverside)