###Install pip3###
`wget https://bootstrap.pypa.io/get-pip.py`

`python3.4 get-pip.py`

###Install Pylgtv###
`git clone https://github.com/TheRealLink/pylgtv.git`

`cd pylgtv`

`python3.4 setup.py install`

###Install notification script in jeedom###
`wget https://raw.githubusercontent.com/jbfuzier/Jeedom/master/notification_tv.py`

`mv notification_tv.py /var/www/html/plugins/script/core/ressources`

`cd /var/www/html/plugins/script/core/ressources`

`chmod 755 notification_tv.py`

`chown www-data:www-data notification_tv.py`

###Config in jeedom###
Plugins > Programmation > Scripts

Ajouter

![Config Picture](https://github.com/jbfuzier/Jeedom/raw/master/screenshots/jeedom_notification_lg.png)