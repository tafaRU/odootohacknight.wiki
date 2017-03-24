# Requisiti

* sistema Debian/Ubuntu (Python 2.7) con accesso root
* `sudo apt-get install python-virtualenv`
* git installato e configurato
* account su https://github.com/ (meglio se con chiave SSH pubblica caricata)

# Installazione dipendenze
## Less CSS via nodejs

* `$ sudo apt-get install npm # Install NodeJs and its package manager`  
* `$ sudo ln -s /usr/bin/nodejs /usr/bin/node # call node runs nodejs`  
* `$ sudo npm install -g less less-plugin-clean-css #Install less compilers`

## PostgreSQL
`sudo apt-get install postgresql`

## wkhtmltopdf
La versione consigliata è la 0.12.1 che si può scaricare da [qui](https://wkhtmltopdf.org/downloads.html).  
**Nota per Ubuntu**: per versioni >= 14.04 usare [wkhtmltox-0.12.1_linux-trusty-amd64.deb](http://download.gna.org/wkhtmltopdf/0.12/0.12.1/wkhtmltox-0.12.1_linux-trusty-amd64.deb)  
Scaricarlo con wget e installarlo con sudo dpkg -i

## C libraries
`sudo apt-get install gcc python2.7-dev libxml2-dev libxslt1-dev libevent-dev libsasl2-dev libldap2-dev libpq-dev libpng12-dev libjpeg-dev`

# Configurazione
## PostgreSQL
`$ sudo -u postgres createuser --createdb $(whoami)`  
`$ createdb $(whoami)`