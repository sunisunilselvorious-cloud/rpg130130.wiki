****Scelte progettuali e limiti****

_Principi SOLID: dove si vedono nel codice_

| Principio | Dove |
|---|---|
| Single Responsibility | `GameUI` mostra; `GameSession` tiene lo stato e le regole di sessione; `CombatSystem` orchestra un turno; `DamageCalculator` calcola il danno; `Inventory` gestisce gli oggetti; `FileGameRepository` legge e scrive file. |
| Open/Closed |Nuove regole di danno, oggetti e sistemi di salvataggio sono nuove classi che implementano un'interfaccia esistente, senza modificare le classi che le usano. Per le azioni di combattimento `CombatSystem.playTurn` accetta già qualsiasi `CombatAction`; offrire più azioni al giocatore richiede però di aggiungere un parametro a `GameSession.fight` (vedi "Estensione del progetto"). |
| Liskov | `Player` ed `Enemy` sono usati come `GameCharacter` dove serve solo un personaggio generico (`CombatAction`, `DamageCalculator`, `Consumable`). |
| Interface Segregation | `Equipment` e `Consumable` sono interfacce piccole e separate. |
| Dependency Inversion | `GameSession` dipende da `GameRepository`, `CombatAction` e `Supplier`; `CombatSystem` da `CombatAction`; `BasicAttack` da `DamageCalculator`. Le classi concrete si scelgono solo in `GameConfig`. |

***


_Test automatici_

I test JUnit (cartella `src/test`) verificano:

- il turno di combattimento (contrattacco del nemico, nemico morto, sconfitta del giocatore), con un calcolatore di danno fisso;
- il calcolatore casuale, con un seme fisso;
- bonus delle armi e effetto delle pozioni;
- salvataggio e caricamento su file temporaneo, compreso un file in formato vecchio;
- `GameSession` con un repository in memoria, senza file né interfaccia;
- l'inventario iniziale dell'eroe (una spada e due pozioni) e il suo uso nella sessione di gioco.
I test funzionano senza JavaFX perché le dipendenze sono iniettate.

***


_Limiti noti_

- Le pozioni non sono utilizzabili dall'interfaccia e l'inventario non viene salvato: dopo un caricamento l'eroe perde la spada e le pozioni iniziali.
- C'è una sola azione di combattimento (attacco base) e un solo nemico per partita.
- Dopo un caricamento il nemico riparte da zero.
- Nessuna ricompensa o avanzamento tra battaglie.
- Il salvataggio ha un solo slot.
- I package `model` e `item` si conoscono a vicenda (`Player` usa `Inventory`, `Consumable` agisce su `GameCharacter`): è una dipendenza ciclica tra package, accettata per semplicità. Una separazione più netta metterebbe le interfacce degli oggetti in un package a parte.

***


_Sviluppi possibili_

Uso delle pozioni dall'interfaccia, più azioni di combattimento, sequenza di nemici con
ricompense, salvataggio dell'inventario, interfaccia web o mobile sopra `GameSession`.