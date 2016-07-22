Welcome to the Python-Scripting-with-PHP-in-Apache wiki!

# Tutorial on how to create a Python script to ssh to network equipments and run it in Apache.#

We will be using Ubuntu 16 for this. Ubuntu 16 comes pre-installed with Python

After Ubuntu is installed you will need to install the following:

Install the Apache2 web server: 

_sudo apt-get install apache2_
Install PHP:
 
_sudo apt-get install php_
Install the paramiko library for Python. We will use this to ssh to the network equipment and send commands:

_sudo apt-get install python-pip python-dev build-essential _
_sudo pip install --upgrade pip _
_sudo pip install --upgrade virtualenv _
sudo apt-get install python-dev
sudo apt-get install libffi-dev
sudo pip install -U cffi
sudo apt-get install libssl-dev
sudo apt-get install openssl
pip install cryptography
pip install paramiko

Then we go to where the default apache webpage is saved

cd /var/www/html

We create a test folder:

sudo mkdir test
cd test



