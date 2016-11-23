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
````
See more [here](https://gist.github.com/Atem18/4696071).  At this point, we need a domain name so we can serve the internet.  More on that is documented [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean).  Let's assume we have the domain name (www.) *yourdomain.tld*.  To get and set up a domain name, go [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean).

To find hostname:
````BASH
hostname
````
To find domain name:
````BASH
dnsdomainname
````
More [here](https://www.cyberciti.biz/faq/find-my-linux-machine-name/).

Next we need to edit nginx.conf.  Open the file (it's in the main project directory) and edit as follows:

1. Change server_name to your hostname.
2. Change .domain.ltd to your domain name.
3. Change ip.address to your global ip address.
4. Edit any other settings however you'd like.

More information on this file can be found [here](https://gist.github.com/Atem18/4696071).

Next,
````BASH
sudo mv /path/to/your/project/nginx.conf /etc/nginx/sites-enabled/
sudo /etc/init.d/nginx restart
gunicorn geodjango.wsgi:app
````

... and you're good to go!  The server should now be available to the entire internet.  For example, 

> http://www.yourdomain.com/usernames

... should return the http object with the Javascript variable containing all the usernames in the database.

Complete citations: [1](https://gist.github.com/Atem18/4696071), [2](https://github.com/DigitalOcean-User-Projects/Articles-and-Tutorials/blob/master/set_hostname_fqdn_on_ubuntu_centos.md), [3](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean), [4](https://github.com/sosedoff/pgweb/wiki/Usage), [5](https://github.com/KathmanduLivingLabs/ifrc-map-serverside)