If you want to install and test the [Develop](https://github.com/mgadi/naemonbox/tree/Develop) branch

#  Download Naemonbox (develop branch)

````
mkdir ~/tmp
cd ~/tmp
git clone -b develop https://github.com/mgadi/naemonbox.git
wget https://github.com/mgadi/naemonbox/archive/develop.zip
unzip develop.zip 
````
#  Run the Naemonbox DEVELOP version

````
cd ~/tmp/naemonbox-develop
./install

````
# How to report a bug ?

First of all, try to run naemonbox --searcherrors this will look at the Apache, Mysql, Naemon and syslog logs to give a lot of information.

You need a GitHub account (it's free...) to log bug on the Naemonbox' tracker.

Click on this link and enter the following informations:

    Naemonbox version (can be retreived with the naemonbox --version command)
    System configuration: Operating system name and version (output of uname -a on GNU/Linux)
    Problem description (in English) and optionnaly error message displayed 
    A copy/paste of relevant messages in the logs file (naemonbox --searcherrors result)

Thanks !

