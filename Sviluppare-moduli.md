Sviluppare in Odoo equivale quasi sempre a creare un nuovo modulo.
> Everything in Odoo thus starts and ends with modules.

# Struttura di Odoo
Odoo si base su una struttura di tipo **MVC** dove:

* **Model** layer: in cui descrivere la struttura dei dati
* **View** layer: in cui descrivere le viste
* **Controller** layer: in cui aggiungere la business logic

Uno dei principali punti di forza di Odoo è il meccanismo di **ereditarietà** che può essere applicata a tutti e tre i livelli: data models, business logic e user interface.

La cartella `odoo` contiene il codice base ed in particolare l'implementazione dell'ORM.  
La cartella `odoo/addons` contiene i moduli fondamentali: product, account, sale, ...

# Struttura di un modulo

La struttura minimale di un modulo è rappresentata da una cartella contenente i seguenti file:

* `__manifest__.py`: descrittore del modulo
* `__init__.py`: package Python

## File manifest
Il manifest file è un dizionario Python in cui solo l'attributo `name` è obbligatorio.  
Per vedere quali altri attributi sono ammessi fare riferimento a https://www.odoo.com/documentation/10.0/reference/module.html#reference-module-manifest  
A partire dalla versione 8.0 al posto di `description` si può usare un file `README.rst` o `README.md`.

# Aggiornare un modulo

L'aggiornamento di un modulo e il riavvio del server sono le operazioni più frequenti che ci si trova a dover fare durante lo sviluppo di un modulo. Quando le modifiche coinvolgono solo la business logic all'interno di file Python può essere sufficiente un semplice riavvio.  
Si noti che quando un modulo viene aggiornato, anche tutte le sue dipendenze vengono aggiornate. Questo è fondamentale per mantenere integro il meccanismo di ereditarietà.

A partire dalla 10.0 è disponibile una nuova opzione con cui avviare il server: `--dev=all`.  
Essa abilita le seguenti funzionalità:

* reload automatico del codice Python senza necessità di riavvio
* lettura della definizione delle view direttamente dai file XML

# Model layer

I model descrivono dei business object come product, sale order, o partner(customer, supplier, ...). 
Si implementano utilizzando una classe Python che eredita da `models.Model`. L'ORM a sua volta li traduce in database object e se ne prende cura durante l'installazione e aggiornamento dei moduli.

Da qui in avanti prendiamo come riferimento il modulo [todo_app](https://github.com/tafaRU/odootohacknight/tree/master/sample_code/todo_app)

```
from odoo import models, fields
class TodoTask(models.Model):
```

La riga successiva imposta l'attributo `_name`:

```
    _name = 'todo.task'
```

che Odoo usa come identificativo per i suoi model.

Dopo aver installato il modulo `todo_app` proviamo a verificare che il nuovo model sia stato effettivamente creato.  
Per farlo abilitiamo prima i Developer tools, poi accediamo al menu `Technical | Database Structure | Models` ed infine proviamo a cercare per `todo.task`.

[[https://github.com/tafaRU/odootohacknight/blob/master/img/odoo10c_models_structure.png|alt=Odoo Models Structure]]

# View layer

Le viste sono definite attraverso l'uso di file XML, che vengono usati dal web client framework per generare l'HTML.

Possiamo avere menu item che possono attivare delle action che a loro volta aprono delle viste. Odoo dispone di diversi tipi di viste, tra le principali citiamo:

* vista di tipo **Form**
* vista di tipo **Tree**
* vista di tipo **Search**

I record definiti nei file XML vengono storati in tabelle del database. Essi devono contenere l'attributo `id` anche chiamato **XML ID** che viene usato per identificare in modo univoco i vari elementi definiti all'interno del modulo, ed è anche usato negli altri moduli per fare riferimento ad essi.
 
Includiamo i file XML contenuti nella cartella `views` di `todo_app` all'interno dell'attributo `data` contenuto all'interno del file manifest.  
Procediamo per gradi:

1. includiamo il file `views/todo_menu.xml`, aggiorniamo il modulo e verifichiamo cos'è successo
2. includiamo il file `views/todo_view.xml`, aggiorniamo il modulo e verifichiamo cos'è successo

Il più importante attributo contenuto nel model `ir.ui.view` è `arch` che contiene la definizione della vista.  
Nelle viste form  si consiglia di usare gli elementi `<sheet>`, `header` per avere una visualizzazione ottimale.

# Control layer

La business logic viene aggiunta nel codice Python utilizzando i metodi della classe. Per interagire con l'ORM si usano le sue [API](https://www.odoo.com/documentation/10.0/reference/orm.html).

```
from odoo import api
```

Poiché i metodi possono essere chiamati tramite XML-RPC è opportuno che non ritornino mai `None` ma `True`.

# Sicurezza

Provando a caricare il modulo nel log del server viene mostrato:

```
2017-03-30 12:34:35,268 17953 WARNING odoo-test odoo.modules.loading:
The model todo.task has no access rules, consider adding one.
E.g. access_todo_task,access_todo_task,model_todo_task,,1,0,0,0
```
Significa che il nuovo model può essere usato solo dall'utente `admin` per cui vengono ignorate le data access rules. Per eliminare il WARNING aggiungiamo a `data` il file `security/ir.model.access.csv` e riaggiorniamo il modulo.

Le regole di sicurezza possono essere definite anche a livello di riga grazie alle record rules.  
Ad esempio per fare in modo che i task creati da noi non siano visibili ad altri utenti: aggiungiamo a `data` il file 'security/todo_access_rules.xml`.

# Migliorare la visibilità di un modulo
Per migliorare la visibilità di un modulo si possono apportare due semplici modifiche:

* aggiungere un'icona in `static/description`, es: [OCA icon](https://raw.githubusercontent.com/OCA/maintainer-tools/master/template/module/static/description/icon.png)
* usare un file `README.rst` al posto di `description`, es: [OCA README](https://raw.githubusercontent.com/OCA/maintainer-tools/master/template/module/README.rst)

# Shell command
Così come Python anche Odoo dispone di una shell in cui poter impartire comandi da linea di comando.  
Avviamo Odoo come segue:

```
(odoo-10.0) tafaru at dellxps13 in ~/odoo-dev
$ odoo/odoo-bin shell -c etc/odoo.cfg -d odoo-test
2017-03-30 14:23:58,451 23414 INFO ? odoo: Odoo version 10.0
2017-03-30 14:23:58,451 23414 INFO ? odoo: Using configuration file at /home/tafaru/odoo-dev/etc/odoo.cfg
2017-03-30 14:23:58,451 23414 INFO ? odoo: addons paths: ['/home/tafaru/.local/share/Odoo/addons/10.0',
u'/home/tafaru/odoo-dev/odoo/odoo/addons',
u'/home/tafaru/odoo-dev/odoo/addons',
u'/home/tafaru/odoo-dev/custom-addons']
2017-03-30 14:23:58,451 23414 INFO ? odoo: database: default@default:default
2017-03-30 14:23:58,456 23414 INFO ? odoo.service.server: Initiating shutdown
2017-03-30 14:23:58,457 23414 INFO ? odoo.service.server: Hit CTRL-C again or send a second signal to force the shutdown.
2017-03-30 14:23:58,462 23414 INFO odoo-test odoo.modules.loading: loading 1 modules...
2017-03-30 14:23:58,545 23414 INFO odoo-test odoo.modules.loading: 1 modules loaded in 0.08s, 0 queries
2017-03-30 14:23:58,551 23414 INFO odoo-test odoo.modules.loading: loading 13 modules...
2017-03-30 14:23:58,594 23414 INFO odoo-test odoo.modules.loading: 13 modules loaded in 0.04s, 0 queries
2017-03-30 14:23:58,709 23414 INFO odoo-test odoo.modules.loading: Modules loaded.
env: <odoo.api.Environment object at 0x7f99335f0490>
odoo: <module 'odoo' from '/home/tafaru/odoo-dev/odoo/odoo/__init__.pyc'>
openerp: <module 'odoo' from '/home/tafaru/odoo-dev/odoo/odoo/__init__.pyc'>
self: res.users(1,)
Python 2.7.12+ (default, Sep 17 2016, 12:08:02) 
[GCC 6.2.0 20160914] on linux2
Type "help", "copyright", "credits" or "license" for more information.
(Console)
>>>
```

Happy hacking :wink: 