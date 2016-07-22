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

_sudo apt-get install python-dev_

_sudo apt-get install libffi-dev_

_sudo pip install -U cffi_

_sudo apt-get install libssl-dev_

_sudo apt-get install openssl_

_pip install cryptography_

_pip install paramiko_

Then we go to where the default apache webpage is saved

_cd /var/www/html_

We create a test folder:

_sudo mkdir test_

_cd test_

We create the Python script file in which you will put the contents of script.py. In this script you just need to replace the IP, user, password and the command ran parameters.

_sudo nano test_ssh.py_

We create the PHP file that will reference the python script file, the contents can be found in test.php

_sudo nano test.php_

Now we need to allow apache to run the php file, for this we need to assign permissions to the www-data apache user to the file, we will allow it for the whole folder:

sudo chown -R www-data:www-data /var/www






