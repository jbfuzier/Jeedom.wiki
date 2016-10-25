###Install pip3###
`wget https://bootstrap.pypa.io/get-pip.py`

`python3.4 get-pip.py`

###Install Pylgtv###
`git clone https://github.com/TheRealLink/pylgtv.git`

`cd pylgtv`

`python3.4 setup.py install`

###Install notification script in jeedom###
`wget https://raw.githubusercontent.com/jbfuzier/Jeedom/master/notification_tv.py`

`wget https://raw.githubusercontent.com/jbfuzier/Jeedom/master/notification_tv.sh`

`mv notification_tv.* /var/www/html/plugins/script/core/ressources`

`cd /var/www/html/plugins/script/core/ressources`

`chmod 755 notification_tv.*`

`chown www-data:www-data notification_tv.*`

###Config in jeedom###
Plugins > Programmation > Scripts

Ajouter

! Replacer notification_tv.py par notification_tv.sh dans la config (jeedom ignore le shebang du script python et lance la commande avec l'interpreteur du système python2.7 au lieu de python3).

![Config Picture](https://github.com/jbfuzier/Jeedom/raw/master/screenshots/jeedom_notification_lg.png)