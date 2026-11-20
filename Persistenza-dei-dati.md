La persistenza dei dati è stata realizzata tramite file JSON. Serializzazione e deserializzazione sono svolte dalla libreria Gson. Il file di salvataggio `save.json` è contenuto nella cartella `saves`.<br>
L'implementazione futura di metodi differenti di persistenza è resa possibile grazie all'interfaccia `.persistence.GameSaveRepository`. È possibile trovare un esempio più dettagliato nel capitolo *Estensioni Future*.

## Avvio della partita
All'avvio dell'applicazione, al giocatore vengono presentate due alternative per iniziare la partita: *New Game* e *Load Game*.

### New Game
Permette di creare un nuovo salvataggio, sovrascrivendo quello precedente (se presente).<br>
Il click del pulsante lancia il metodo `startNewGame` di `MainApplication`, che a sua volta chiama il metodo `newSession()`. Quest'ultimo restituisce una istanza di `GameSession` (`.model.GameSession`) con il setup iniziale del gioco. Viene poi caricata la vista principale, collegato il controller, e caricata la finestra di introduzione per il giocatore. In quest'ultima, quando il giocatore inserisce e infine invia il nome della nuova Gilda, il salvataggio viene sovrascritto. In questo modo, nel caso in cui il giocatore avviasse un nuovo salvataggio, ma uscisse dal gioco prima di inviare il nome, il salvataggio precedente (se presente) non verrebbe toccato.
### Load Game
Permette di caricare l'ultimo salvataggio effettuato.<br>
Nel caso in cui il file di salvataggio non sia presente o sia vuoto, il metodo `load` di `JsonGameSaveRepository` restituisce un oggetto `Optional` vuoto, e quindi il salvataggio viene creato da zero, riutilizzando la funzione `startNewGame`.<br>
Nel caso in cui il salvataggio precedente sia terminato in un Game Over, verrà avviata una nuova partita su conferma dell'utente, sempre grazie al riutilizzo del metodo `startNewGame`.<br>
La deserializzazione avviene ricreando l'istanza di `GameSave` (`.persistence.GameSave`) tramite il file di salvataggio.

## Salvataggio della partita
Il salvataggio avviene automaticamente alla fine di ogni giornata, a seguito del click del pulsante *End Day*. Può però essere effettuato anche manualmente tramite il pulsante *Save Game* situato all'interno del *Menu*, accessibile dal pulsante nell'header.
### Salvataggio a fine giornata
Dopo l'aggiornamento delle statistiche della partita scaturito dal click del pulsante *End Day*, viene lanciato il metodo `save` della classe `JsonGameSaveRepository`. Il metodo `GameSave.from(session)` raccoglie i dati da conservare in un record GameSave, che il metodo `toJson` della libreria Gson converte in stringa JSON. Il repository scrive la stringa in un file temporaneo nella stessa cartella di `save.json`. Una volta completata la scrittura, tenta la sostituzione del file di salvataggio con il file temporaneo, tramite `Files.move`. Questa operazione è effettuata in maniera atomica con l'opzione `ATOMIC_MOVE`, se supportata. In questo modo, se la scrittura del file temporaneo si interrompe, il salvataggio precedente non viene sovrascritto.
### Salvataggio manuale
Il salvataggio sfrutta lo stesso metodo `save` utilizzato dal salvataggio automatico.

## Game Over
Al termine della giornata il metodo `payDailyWages` di `Guild` (`.model.Guild`) calcola l'ammontare giornaliero dei pagamenti per gli eroi. Se la Gilda non può pagare tutti gli eroi, il gioco termina con un Game Over.