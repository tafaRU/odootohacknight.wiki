# Opzioni disponibili
Per vedere tutte le opzioni disponibili si può utilizzare il seguente comando:
```
$ odoo/odoo-bin -h
```
In ambito di sviluppo moduli Odoo tra le opzioni da linea di comando più utilizzate troviamo:
* `-i`: installa uno o più moduli;
* `-u`: aggiorna uno o più moduli;
* `-u all`: aggiorna tutti i moduli;
* `-d DB_NAME`: specifica il nome del database.

Per una guida più esaustiva si può far riferimento a https://www.odoo.com/documentation/10.0/reference/cmdline.html

# File di configurazione
Salviamo la configurazione in un file:

```
$ mkdir etc
$ odoo/odoo-bin -s -c etc/odoo.cfg --stop-after-init
```

# Opzioni principali
## Master password
Di default la master password è admin, per cambiarla occorre modificare l'opzione `admin_passwd`.
## Addons path
Per aggiungere moduli all'istanza si deve modificare l'opzione `addons_path` specificando una lista di path in cui si trovano i moduli (separati da virgola).

L'addons path è visibile nel log del server:
```
2017-03-29 19:37:44,262 31370 INFO ? odoo: addons paths:
['/home/tafaru/.local/share/Odoo/addons/10.0', 
u'/home/tafaru/odoo-dev/odoo/odoo/addons', u'/home/tafaru/odoo-dev/odoo/addons']
```
## Db filter
Per filtrare i database su cui lavorare si può utilizzare l'opzione `dbfilter` che accetta anche le espressioni regolari.
## Data dir
L'opzione `data_dir` indica dove sono salvati gli allegati e i dati delle sessioni.