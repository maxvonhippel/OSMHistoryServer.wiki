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
See more [here](https://gist.github.com/Atem18/4696071).  At this point, we need a domain name so we can serve the internet.  More on that is documented [here](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-host-name-with-digitalocean).  Let's assume we have the domain name (www.) *yourdomain.tld*.  We proceed as follows:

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