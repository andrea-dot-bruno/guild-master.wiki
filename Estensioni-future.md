A seguire sono illustrati alcuni esempi di modifica o estensione del codice. 
## Nuova classe di eroi
Una delle più ovvie estensioni di Guild Master sta nell'aggiungere una nuova classe di eroi, come per esempio il *Rogue*. È immediato pensare che la nuova classe abbia anche delle armi ad essa dedicate, perciò iniziamo creando, nel package `.model.weapons.rogueWeapons`, l'interfaccia `RogueWeapon`, che deve estendere quella `Equippable`. Aggiungiamo inoltre questa interfaccia tra quelle estese da `NoClassWeapon`, in modo tale che anche il Rogue possa sfruttare quelle armi. Creiamo quindi alcune armi dedicate alla nuova classe. Tutte queste devono estendere la classe `Weapon` e implementare `RogueWeapon`. A questo punto, è dunque necessario creare la classe Java del nuovo eroe, `Rogue.java`, da inserire nel package `.model.heroes`, nel seguente modo: 
```java
public class Rogue extends Hero<RogueWeapon> {...}
```
Possiamo quindi aggiungere gli sprite per il Rogue in `assets/rogue-icons` e registrarli nel catalogo `catalogs/heroes.json`.
Possiamo ora modificare la classe RandomHeroBuilder, aggiungendo alla lista `PROFILES` il nuovo `HeroProfile` dedicato alla nuova classe, che comprende il puntatore al costruttore della classe, il gruppo di icone corrispondenti e i costruttori delle nuove armi dedicate (in ordine di rarità).
Infine, per adeguare anche la persistenza, aggiungiamo `ROGUE` a `HeroType` e aggiungiamo i casi dedicati negli switch di `from` e `restore` in `HeroSave`. Lo stesso vale per le nuove armi nelle classi, aggiornando i metodi `from` e `createFor` in `WeaponType`.
## Interfaccia grafica
Se per caso vi fosse necessità di pubblicare il gioco su una pagina web, invece che un pacchetto scaricabile ed eseguibile, la modularità del pattern MVC permette di mantenere tutte le classi che gestiscono la logica interna dell'app, come eroi, armi dungeon e spedizioni, dovendo quindi sviluppare semplicemente il mezzo di fruizione grafico del progetto. Tutti i metodi per recuperare i dati necessari, al fine di mostrarli nell'interfaccia utente, sono esposti dalle classi del package `.model`.
## Persistenza dati
Nel momento in cui si volesse modificare il sistema di salvataggio e caricamento dei dati, sostituendo quello JSON con, per esempio, un file XML, basta semplicemente implementare la nuova logica in una classe, come `XMLGameSaveRepository`, sempre utilizzando la stessa interfaccia `.persistence.GameSaveRepository`. È necessario quindi modificare solo la creazione dell'oggetto nel metodo `start` di `.app.MainApplication`.<br>
Per esempio:
```java
it.unicam.cs.mpgc.rpg130419.app.MainApplication

public void start(Stage stage) throws IOException {
    ...
    GameSaveRepository saves = new XMLGameSaveRepository(saveFile);
    ...
}
```
