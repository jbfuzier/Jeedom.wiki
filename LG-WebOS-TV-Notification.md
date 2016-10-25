git clone https://github.com/TheRealLink/pylgtv.git

wget https://bootstrap.pypa.io/get-pip.py
python3.4 get-pip.py

cd pylgtv
python3.4 setup.py install

mv notification_tv.py /var/www/html/plugins/script/core/ressources
cd /var/www/html/plugins/script/core/ressources
chmod 755 notification_tv.py
chown www-data:www-data notification_tv.py