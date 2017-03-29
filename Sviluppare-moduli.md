Sviluppare in Odoo equivale quasi sempre a creare un nuovo modulo.
> Everything in Odoo thus starts and ends with modules.

# Struttura di Odoo
Odoo si base su una struttura di tipo **MVC** dove:

* **Model** layer: in cui descrivere la struttura dei dati
* **View** layer: in cui descrivere le viste
* **Controller** layer: in cui aggiungere la business logic

Uno dei principali punti di forza di Odoo è il meccanismo di **ereditarietà** la quale può essere applicata a tutti e tre i livelli: data models, business logic e user interface.

La cartella `odoo` contiene il codice base ed in particolare l'implementazione dell'ORM.  
La cartella `odoo/addons` contiene i moduli fondamentali: product, account, sale, ...

# Struttura di un modulo

La struttura minimale di un modulo è rappresentata da una cartella contenente:

* `__manifest__.py`: descrittore del modulo
* `__init__.py`: package Python

## File manifest
Il manifest file è un dizionario Python in cui solo l'attributo `name` è obbligatorio.  
Per vedere quali altri attributi sono ammessi fare riferimento a https://www.odoo.com/documentation/10.0/reference/module.html#reference-module-manifest  
A partire dalla versione 8.0 al posto di `description` si può usare un file `README.rst` o `README.md`.