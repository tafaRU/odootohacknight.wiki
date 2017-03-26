# Obiettivo
Creare un ambiente di sviluppo per Odoo 10.0.  
Il modo migliore per farlo è partire dai suoi sorgenti disponibili su [GitHub](https://github.com/odoo/odoo).

# Requisiti

* sistema Debian/Ubuntu (Python 2.7) con accesso root
* `sudo apt-get install python-virtualenv`
* git installato e configurato
* account su https://github.com (meglio se con chiave SSH pubblica caricata)

# Installazione dipendenze
## Less CSS via nodejs

```
* $ sudo apt-get install npm # Install NodeJs and its package manager
* $ sudo ln -s /usr/bin/nodejs /usr/bin/node # call node runs nodejs  
* $ sudo npm install -g less less-plugin-clean-css #Install less compilers
```

## PostgreSQL
`sudo apt-get install postgresql`

### Configurazione
Odoo usa il modulo Python `psycopg2` per accedere a PostgreSQL database.  
Creiamo un role con lo stesso nome del nostro utente: 
```
$ sudo -u postgres createuser --createdb $(whoami)
```
Così facendo la connessione avverrà tramite Unix domain sockets e sarà senza password.

Inoltre se vogliamo poter eseguire il comando `psql` con il nostro utente:
```
$ createdb $(whoami)
```

## wkhtmltopdf
Odoo usa [wkhtmltopd](https://wkhtmltopdf.org) per la generazione di report in formato pdf.  
La versione consigliata è la 0.12.1 che si può scaricare da [qui](https://wkhtmltopdf.org/downloads.html).  
**Nota per Ubuntu**: per versioni >= 14.04 usare [wkhtmltox-0.12.1_linux-trusty-amd64.deb](http://download.gna.org/wkhtmltopdf/0.12/0.12.1/wkhtmltox-0.12.1_linux-trusty-amd64.deb).  
**Nota per Debian**: per Jessie si possono usare http://nightly.odoo.com/extra.  
Scaricare il deb con `wget` e installarlo con `sudo dpkg -i`.

## C libraries
```
sudo apt-get install gcc python2.7-dev libxml2-dev libxslt1-dev libevent-dev libsasl2-dev libldap2-dev libpq-dev libpng12-dev libjpeg-dev
```

## Python libraries
Cloniamo il codice base di Odoo:

```
$ mkdir ~/odoo-dev
$ cd ~/odoo-dev
$ git clone -b 10.0 --single-branch https://github.com/odoo/odoo.git
```

Creiamo un odoo-10 virtualenv e attiviamolo:

```
$ virtualenv ~/odoo-10.0
$ source ~/odoo-10.0/bin/activate
```

Installiamo le dipendenze Python nel virtualenv:

`$ pip install -r odoo/requirements.txt`

# Operazioni finali

Creiamo e avviamo la nostra prima istanza Odoo (con dati demo):

```
$ createdb odoo-test
$ odoo/odoo-bin -d odoo-test --addons-path=odoo/addons --db-filter=odoo-test$
```

Odoo include un HTTP server, basato su http://werkzeug.pocoo.org, e di default è in ascolto sulla porta 8069.  
Pertanto arrivati a questo punto sarà sufficiente far puntare il browser a http://localhost:8069 e autenticarsi con admin/admin.

[[https://github.com/tafaRU/odootohacknight/blob/master/img/odoo10c_home_page.png|alt=Odoo Home Page]]