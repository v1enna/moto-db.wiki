# Architettura

MotoDB è strutturato in modo tale che ogni componente sia più o meno indipendente dalle altre, e che i singoli sistemi interagiscano fra di loro in modo ordinato e coerente. Tutti i sistemi per la quale è prevista un'interazione multisistemica sono chiamati Actors (o Attori). Un Actor, in sostanza, è una classe pubblica, talvolta evocabile staticamente, che invia o riceve informazioni da altri Actors. Un Actor, per essere tale, deve inviare e ricevere informazioni. Si intende sottolineare questo passaggio: un attore non può _soltanto_ ricevere, o _soltanto_ inviare, informazioni. Deve fare entrambe le cose, obbligatoriamente.

Da questo tipo di astrazione è facilmente intuibile del perchè - ad esempio - la masterclass App, che permette di avviare MotoDB, non sia un Actor: infatti, **la classe App si limita ad inviare informazioni**, ed in particolare avvia l'hub di MotoDB -- e nient'altro. App, dunque, non riceve alcuna informazione, ma si limita a pingare un'altra classe in un pacchetto diverso, segnalando di eseguire la routine di avvio (connessione al database, creazione delle interfacce grafiche e via dicendo). Diversamente, invece, MotoDB, che rappresenta una sorta di "centralino" dell'applicativo, **estrapola le informazioni dal file di configurazione** (`db_name`, `db_username`, `db_password`), e cioè riceve delle informazioni, per poi inviarle ad un altro sistema, `DBConnectionPool` di [JDBC](https://it.wikipedia.org/wiki/Java_DataBase_Connectivity), il quale a sua volta riceverà tali informazioni per poi comunicare un responso (_connessione accettata_, _connessione rifiutata_) a MotoDB.

MotoDB quindi invia e riceve informazioni, e ciò lo rende un Actor.

Analogamente, di seguito vengono elencati gli Actors attualmente implementati.
|Actor|Descrizione|
|:---: |---|
| **`MotoDB`** |prova|
| **`DBConnectionPool`** |prova|
| **`DBHandler`** |prova|
| **`MainViewer`** |prova|
| **`QueryViewer`** |prova|
| **`DebugViewer`** |prova|
| **`QueryBuilder`** |prova|
| **`DebugFormat`** |prova|
| **`Abstract.Actor`** |prova|

Invece, le classi che non sono classificabili come Actors sono le seguenti.
|Actor|Descrizione|
|:---: |---|
| **`App`** |Pinga `MotoDB` e **richiede l'esecuzione dei controlli di routine**. E' l'unica classe con un metodo `main()`, motivo per cui il software va avviato tramite compilazione da questa classe. App non è dotata di alcun costruttore o metodo particolare; eventuali interazioni sono affidate agli Actors.|
| **`Operation`** |Definizione del concetto di _**operazione**_ nell'ambito del progetto di Basi di Dati. Un'operazione consiste in una query e una descrizione, entrambe rappresentate come stringhe. E' dotata di un semplice costruttore e di due metodi _getters_ per ottenere i dati dell'operazione richiesta. L'assenza di metodi _setters_ è dovuta all'immutabilità dei dati della generica istanza di `Operation`, la quale sarà sicuramente dichiarata ed inizializzata in `Config`, e in nessun'altra classe. `Operation` non riceve dati, ma può essere evocata dagli Actors per inviare le informazioni dell'operazione selezionata dagli utenti.|
| **`Config`** |Dizionario delle impostazioni di MotoDB. Quasi **tutto ciò che è visibile a schermo**, come ad esempio le **interfacce grafiche** e i **messaggi stampati** a video, sono configurabili in questo file, il quale si articola in più sottosezioni in base al sistema che si sta tentando di modificare. Oltre alle **configurazioni grafiche**, sono anche disponibili impostazioni più o meno tecniche, come le credenziali di accesso al database, l'abilitazione della modalità di debug, il nome del progetto, il percorso dell'icona del software e via dicendo. Una [lista completa delle impostazioni](https://github.com/v1enna/moto-db/wiki/Configurazione) e dei valori predefiniti può essere consultata nella documentazione. Si osservi che la classe `Config` non riceve alcun dato, ma si limita ad inviarli (venendo evocata staticamente) dagli Actors. Considerata la natura stessa dell'ampia personalizzabilità di questo software, `Config` è richiamato molto spesso in quasi tutte le classi, e i suoi campi sono immutabili.|


L'idea di suddividere la definizione degli at attori, le interfacce grafiche (_views_) e la logica (_controllers_) ricorda esattamente il pattern Model-View-Controller, che ha ispirato parzialmente l'architettura di questo software.

![Arch](https://i.gyazo.com/ceb6a46fb8e3de29d174e930fdbe987e.png)