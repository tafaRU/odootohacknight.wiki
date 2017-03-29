Sviluppare in Odoo equivale quasi sempre a creare un nuovo modulo.
> Everything in Odoo thus starts and ends with modules.
 
Odoo ha una struttua di tipo **MVC** dove:

* **Model** layer: in cui descrivere la struttura dei dati;
* **View** layer: in cui descrivere le viste;
* **Controller** layer: in cui aggiungere la business logic.

Uno dei principali punti di forza di Odoo è il meccanismo di **ereditarietà** la quale può essere applicata a tutti e tre i livelli: data models, business logic e user interface.

# Struttura di un modulo

La struttura minimale di un modulo è una cartella contenente:

* `__manifest__.py`: descrittore del modulo
* `__init__.py`: package Python

Il manifest file è un dizionario Python in cui solo l'attributo `name` è obbligatorio.