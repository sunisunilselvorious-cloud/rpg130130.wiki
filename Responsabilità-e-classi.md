****Responsabilità e classi****

_Idea di fondo_

Il progetto separa 
- regole di gioco
- stato della partita
- persistenza 
- interfaccia grafica. 
Solo il package `ui` conosce JavaFX: tutto il resto è codice
Java puro, quindi riutilizzabile da un'altra interfaccia (web, mobile). Le classi concrete si scelgono in un solo punto, `GameConfig`.

***

_Struttura dei package_

| Package | Classi e interfacce | Dipende da |
|---|---|---|
| `model` | `GameCharacter`, `Player`, `Enemy` | `item` (solo `Player`, per l'inventario) |
| `item` | `Item`, `Equipment`, `Consumable`, `Weapon`, `Potion`, `Inventory` | `model` (`Consumable` e `Inventory` agiscono su `GameCharacter`) |
| `combat` | `CombatSystem`, `CombatAction`, `BasicAttack`, `DamageCalculator`, `RandomDamageCalculator`, `Damage`, `AttackReport`, `BattleResult`, `BattleState` | `model` |
| `game` | `GameSession` | `combat`, `model`, `persistence` (solo l'interfaccia) |
| `persistence` | `GameRepository`, `FileGameRepository`, `PlayerSnapshot` | `model` |
| `ui` | `GameUI` | `game`, `combat` (solo i risultati dei turni), `model` (solo lettura), JavaFX |
| radice | `GameConfig` | tutti: è l'unico che conosce le classi concrete |

***

_Diagramma delle classi_

```mermaid
classDiagram
    class GameUI
    class GameConfig
    class GameSession
    class CombatSystem
    class CombatAction
    <<interface>> CombatAction
    class BasicAttack
    class DamageCalculator
    <<interface>> DamageCalculator
    class RandomDamageCalculator
    class GameRepository
    <<interface>> GameRepository
    class FileGameRepository
    class PlayerSnapshot
    class GameCharacter
    <<abstract>> GameCharacter
    class Player
    class Enemy
    class Inventory
    class Item
    <<interface>> Item
    class Equipment
    <<interface>> Equipment
    class Consumable
    <<interface>> Consumable

    GameUI --> GameSession
    GameConfig ..> GameSession : assembla
    GameConfig ..> RandomDamageCalculator : sceglie
    GameConfig ..> FileGameRepository : sceglie
    GameSession --> CombatSystem
    GameSession --> GameRepository
    CombatSystem --> CombatAction
    CombatAction <|.. BasicAttack
    BasicAttack --> DamageCalculator
    DamageCalculator <|.. RandomDamageCalculator
    GameRepository <|.. FileGameRepository
    FileGameRepository ..> PlayerSnapshot
    GameCharacter <|-- Player
    GameCharacter <|-- Enemy
    Player --> Inventory
    Inventory --> Item
    Item <|-- Equipment
    Item <|-- Consumable
```

***

_Flusso di un turno di combattimento_

1. L'utente preme "Combatti": `GameUI` chiama `GameSession.fight()`.
2. `GameSession` verifica che la battaglia sia in corso e chiama
   `CombatSystem.playTurn(player, enemy, playerAction)`.
3. `CombatSystem` esegue l'azione del giocatore (`BasicAttack.execute`), che chiede il
   danno a `DamageCalculator` e lo applica al nemico.
4. Se il nemico è ancora vivo, `CombatSystem` esegue l'azione del nemico, cioè il suo
   contrattacco sul giocatore.
5. `CombatSystem` restituisce un `BattleResult`: gli `AttackReport` dei colpi e lo
   `BattleState` finale.
6. `GameSession` memorizza il nuovo stato. `GameUI` trasforma gli `AttackReport` in righe
   di log (`describe`), mostra l'esito e aggiorna HP, barre e pulsante (`refresh`).

***

_Package `model`_

| Classe | Responsabilità | Metodi principali |
|---|---|---|
| `GameCharacter` | Classe astratta con ciò che hanno in comune tutti i personaggi: nome, HP massimi e correnti, attacco base. Gli HP restano sempre tra 0 e il massimo. | `takeDamage`, `heal`, `isAlive`, `getAttack`, `getBaseAttack`, `getName`, `getHp`, `getMaxHp` |
| `Player` | Il giocatore. Aggiunge un `Inventory`: l'attacco effettivo è l'attacco base più i bonus degli oggetti. Può usare oggetti consumabili. Ha due costruttori: uno per una partita nuova (HP pieni), uno per ripristinare un salvataggio. | `getAttack` (override), `addItem`, `use` |
| `Enemy` | Un nemico. Per ora non aggiunge nulla a `GameCharacter`: è il punto in cui si aggiungeranno nemici con comportamenti propri. | (eredita da `GameCharacter`) |

***

_Package `item`_

| Tipo | Responsabilità | Metodi principali |
|---|---|---|
| `Item` (interfaccia) | Qualsiasi oggetto: ha solo un nome. | `name` |
| `Equipment` (interfaccia) | Oggetto con un bonus di attacco passivo mentre è nell'inventario. | `bonusAttack` |
| `Consumable` (interfaccia) | Oggetto con un effetto una tantum su un personaggio, poi viene consumato. | `use` |
| `Weapon` (record) | `Equipment` con un bonus di attacco. | `bonusAttack` |
| `Potion` (record) | `Consumable` che cura una quantità di HP. | `use` |
| `Inventory` | Contiene gli oggetti. Calcola il bonus di attacco totale con le Stream API e gestisce il consumo di un oggetto. Non conosce `Weapon` né `Potion`, solo le interfacce. | `add`, `getTotalAttackBonus`, `consume`, `getItems` |

`Equipment` e `Consumable` sono separate perché una spada non ha senso con un metodo
`use()`: ogni oggetto implementa solo ciò che gli serve.

***

_Package `combat`_

| Tipo | Responsabilità | Metodi principali |
|---|---|---|
| `CombatSystem` | Orchestra **un turno**: azione del giocatore e, se il nemico è vivo, suo contrattacco. Restituisce un `BattleResult`. Non stampa nulla e non decide come si calcola il danno. | `playTurn`, `stateOf` |
| `CombatAction` (interfaccia) | Un'azione di combattimento: chi agisce e su chi. | `execute` |
| `BasicAttack` | Attacco semplice: chiede il danno a un `DamageCalculator` e lo applica al bersaglio. | `execute` |
| `DamageCalculator` (interfaccia) | Regola con cui si calcola il danno. | `calculate` |
| `RandomDamageCalculator` | Danno = attacco del personaggio ± 5; con il 15% di probabilità è un colpo critico (danno raddoppiato); minimo 1. Riceve il `Random` dal costruttore, quindi nei test si usa un seme fisso. | `calculate` |
| `Damage` (record) | Quantità di danno e se è critico. | `amount`, `critical` |
| `AttackReport` (record) | Descrizione di un singolo attacco, pronta per essere mostrata da una qualsiasi interfaccia. | `attacker`, `defender`, `damage`, `critical` |
| `BattleResult` (record) | Esito di un turno: elenco di `AttackReport` e stato finale. | `reports`, `state` |
| `BattleState` (enum) | `ONGOING`, `PLAYER_WON`, `PLAYER_LOST`. | |

***

_Package `game`_

| Classe | Responsabilità | Metodi principali |
|---|---|---|
| `GameSession` | Stato della partita (giocatore, nemico, esito) e operazioni consentite. Rifiuta di combattere a battaglia finita. Non conosce JavaFX né il formato di salvataggio: riceve tutto dal costruttore (factory di giocatore e nemico, `CombatSystem`, `CombatAction`, `GameRepository`). | `newGame`, `fight`, `save`, `load`, `getPlayer`, `getEnemy`, `getState` |

***

_Package `persistence`_

| Tipo | Responsabilità | Metodi principali |
|---|---|---|
| `GameRepository` (interfaccia) | Contratto per salvare e caricare il giocatore. `load()` restituisce un `Optional`. | `save`, `load` |
| `FileGameRepository` | Implementazione su file JSON con Gson. Un file mancante, vecchio o incompleto produce `Optional.empty()`. Gli errori di lettura e scrittura diventano `UncheckedIOException`. | `save`, `load` |
| `PlayerSnapshot` (record) | Formato salvato su disco: nome, HP massimi, HP correnti, attacco base. Separa il formato del file dal modello. | `from`, `toPlayer` |

***

_Package `ui` e classe `GameConfig`_

| Classe | Responsabilità | Metodi principali |
|---|---|---|
| `GameUI` | Costruisce la finestra JavaFX e inoltra i click a `GameSession`. Mostra gli esiti. Non contiene regole di gioco, né creazione di personaggi, né calcolo del danno. | `start`, `fighterBox`, `refresh`, `describe`, gestori di *Combatti*, *Salva*, *Carica*, *New Game* |
| `GameConfig` | **Composition root**: l'unico punto in cui si scelgono le classi concrete (calcolo del danno, nemico, repository) e si assembla `GameSession`. | `createSession` |

***

_Test associati_

| Test | Cosa verifica |
|---|---|
| `CombatSystemTest` | Contrattacco del nemico, nemico morto che non contrattacca, sconfitta del giocatore |
| `RandomDamageCalculatorTest` | Intervallo del danno e riproducibilità con seme fisso |
| `PlayerTest` | Bonus delle armi, effetto delle pozioni, HP mai sopra il massimo |
| `FileGameRepositoryTest` | File mancante, salvataggio e ricaricamento, file in formato vecchio ignorato |
| `GameSessionTest` | Stato iniziale, battaglia conclusa, nuova partita, salvataggio e caricamento con un repository in memoria |