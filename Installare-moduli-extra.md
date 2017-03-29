# Developer tools
I developer tools solo accessibili dall'utente admin selezionando il menu **Settings**

[[https://github.com/tafaRU/odootohacknight/blob/master/img/odoo10c_developer_tools.png|alt=Developer Tools]]

Entrambi abilitano i menu **Debug** e **Technical**. In aggiunta il developer mode (with assets) disabilita la minificazione di JavaScript e CSS usati dal web client rendendo più semplice il debug client-side.

In alternativa:
* per attivare developer mode: aggiungere all'url `?debug` dopo `/web`;
* per attivare developer mode (with assets): aggiungere all'url `?debug=assets` dopo `/web`;

Il loro corrispondente menu compare dopo aver abilitato uno dei due developer mode:

[[https://github.com/tafaRU/odootohacknight/blob/master/img/odoo10c_developer_tools_menu.png|alt=Developer Tools Menu]]

Il menu **Technical** consente di ispezionare e modificare tutte le configurazioni di Odoo.

# Configurare l'addons path
Supponiamo ad esempio di voler aggiungere alla nostra installazione il modulo https://github.com/OCA/partner-contact/tree/10.0/partner_contact_gender.  
Otteniamo il suo codice con:
```
$ cd ~/odoo-dev
$ git clone https://github.com/OCA/partner-contact.git -b 10.0
```
Aggiungiamo il path della nuova cartella al parametro `addons_path` presente nel file `etc/odoo.cfg`.

Dopo aver riavviato il server verifichiamo nel log che il nuovo path sia stato aggiunto correttamente:
```
2017-03-29 19:37:44,262 31370 INFO ? odoo: addons paths:
```

# Aggiornare la apps list
Per rendere disponibili i nuovi moduli occorre procedere come segue:
1. attivare il developer mode
2. cliccare sul menu **Update Apps List**
3. togliere il filtro Apps
4. cercare il modulo partner_contact_gender ed installarlo
