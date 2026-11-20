Dato che tutte le classi sono racchiuse nel package `it.unicam.cs.mpgc.rpg130419`, d'ora in poi questa parte verrà omessa, inserendo solamente i nomi dei sub-package preceduti da un punto.<br>
Per esempio:<br>
`it.unicam.cs.mpgc.rpg130419.persistence` --> `.persistence`<br>
`it.unicam.cs.mpgc.rpg130419.model.heroes` --> `.model.heroes`<br>
## Pattern MVC
Per l'organizzazione del progetto è stato scelto di suddividere le classi secondo la struttura Model-View-Controller. Questa separazione di responsabilità, insieme alle classi per la persistenza, permette la modularità dell'intero progetto. È possibile, per esempio, implementare un sistema diverso di persistenza senza andare a intaccare le classi degli altri package, oppure è possibile implementare una GUI differente, lasciando la persistenza dei dati già presente. 
## .app
Package che ospita la classe di partenza del gioco. La classe `MainApplication` si occupa infatti di caricare il primo pannello della vista di JavaFX e collegare il suo controller.
## .controller
Package che racchiude i controller usati dalle viste di JavaFX. Di questi, i controller delle finestre di pop-up sono raggruppati in `controller.dialogs`, mentre i controller delle tab della finestra principale in `controller.tabs`.<br>
Tutti questi controller hanno il compito di far reagire dinamicamente gli elementi dell'interfaccia in base ai dati presenti in `model` e rendere interattivi i pulsanti della GUI. 
## .model
Comprende l'insieme di classi che amministrano i dati di gioco, suddivise internamente in ulteriori package.
#### .model.Expedition
Classe che definisce una spedizione. Contiene campi privati che descrivono il dungeon affrontato, la lista degli eroi di cui è composta, il numero di giorni rimanenti e lo stato della spedizione.<br>
Se il numero di giorni rimanenti è zero, calcola automaticamente se la spedizione è stata vinta o persa, aggiornando lo stato della spedizione.
#### .model.GameSession
Classe che raccoglie e gestisce i dati della sessione, come la gilda, il giorno corrente, i dungeon da affrontare, gli eroi disponibili, e lo stato della partita.<br>
#### .model.Guild
Classe che raccoglie e gestisce gli elementi della gilda, come l'oro, i suoi eroi e le sue spedizioni attive. 
#### .model.Wallet
Classe che regola i movimenti effettuati sul saldo dell'oro.
### .model.dungeons
#### .model.dungeons.Dungeon
Classe che identifica un dungeon. Dato che il dungeon è generato automaticamente dalla classe `RandomDungeonBuilder` (`.model.dungeons.RandomDungeonBuilder`), e non ci sono logiche intrinseche al dungeon stesso, ma i suoi dati vengono elaborati al di fuori, questa classe espone solo i suoi valori tramite metodi getter.
#### .model.dungeons.RandomDungeonBuilder
Classe che genera dungeon in maniera casuale.<br>
Costruisce un record interno `DungeonData`, nel quale inserisce un catalogo di stringhe contenenti nomi per i dungeon e i percorsi alle icone, per poi estrarre un elemento ciascuno randomicamente, da assegnare al dungeon finale.
### .model.heroes
#### .model.heroes.Hero
Classe astratta che implementa tutti i campi e i metodi in comune che un eroe dovrebbe avere. Contenendo la classe WeaponSet, anche questa deve specificare il tipo `W` di equipaggiamento permesso. 
#### .model.heroes.HeroLevel
Classe che amministra l'esperienza e il leveling degli eroi.
#### .model.heroes.RandomHeroBuilder
Classe che genera RecruitmentCandidate (ossia il record "eroe + prezzo di ingaggio") in maniera casuale.<br>
Per prima cosa, presenta un record interno `HeroData`, nel quale inserisce un catalogo di stringhe contenenti nomi per gli eroi e i percorsi alle icone, suddivise per classi, per poi estrarre un elemento ciascuno randomicamente, da assegnare all'eroe finale.<br>
Per la creazione effettiva dell'oggetto, invece, estrae in maniera casuale uno dei profili registrati in PROFILES e sceglie un nome dal catalogo comune. Il profilo selezionato associa il costruttore del suo eroe ai ritratti e ai costruttori delle tre armi. Il builder usa poi il profilo per creare l'eroe e assegnare l'arma destra, sorteggiando poi per la presenza dello scudo in quella sinistra, e infine calcola il prezzo.
#### .model.heroes.RecruitmentCandidate
Record che raccoglie gli eroi generati e il loro prezzo di reclutamento, calcolato automaticamente in base alla potenza dell'eroe. Dato che il prezzo di reclutamento, una volta inserito l'eroe nella gilda, non ha più utilità, è stato inserito al di fuori della classe Hero, ma collegato ad essa tramite questo record.
### .model.weapons
I package `.model.weapons.knightWeapons`, `.model.weapons.mageWeapons` e `.model.weapons.noClassWeapons` contengono le classi che definiscono le armi delle varie classi di eroi, oltre a una marker interface per permettere alla rispettiva classe di utilizzare le armi che implementano questa interfaccia.  
#### .model.weapons.Equippable
Interfaccia richiesta da ogni arma del gioco.
#### .model.weapons.Weapon
Classe astratta che implementa l'interfaccia `Equippable`. Le armi concrete estendono questa classe e dichiarano quali eroi possono utilizzarle tramite l'uso delle marker interface `KnightWeapon` e `MageWeapon`. Gli oggetti che invece usano `NoClassWeapon` possono essere assegnati a qualsiasi eroe.
#### .model.weapons.WeaponSet
Classe che raccoglie l'arma destra e sinistra di un eroe, andando a formare il suo equipaggiamento. Il parametro `W` determina quali oggetti possono essere assegnati. 
## .persistence
Comprende tutte le classi, interfacce, record ed enum che si occupano di salvare e recuperare i dati di salvataggio.
#### .persistence.GameSaveRepository 
È l'interfaccia principale di tutto il package. Ogni classe che implementa un tipo diverso di persistenza di questo progetto deve utilizzarla.
#### .persistence.JsonGameSaveRepository
Classe che implementa il salvataggio e il caricamento dei dati in un file JSON, sfruttando i metodi della libreria Gson.
## .view
Racchiude tutte le classi che si occupano di mostrare e gestire le finestre di pop-up.