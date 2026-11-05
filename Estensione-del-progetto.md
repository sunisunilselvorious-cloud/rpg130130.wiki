****Estendere il progetto****

Ogni punto di estensione è un'interfaccia. Dove si sceglie la classe concreta: `GameConfig`.

***


_Un nuovo nemico_

Il nemico è fornito a `GameSession` da una factory (`Supplier<Enemy>`). Per cambiarlo:

    () -> new Enemy("Orco", 200, 12)

Per un nemico con comportamento proprio si crea una sottoclasse di `Enemy` e si usa
quella nella factory.

***


_Un nuovo oggetto_

Si crea una classe che implementa `Equipment` (bonus passivo) o `Consumable` (effetto
una tantum). `Inventory` e `Player` non cambiano.

    public record Shield(String name, int bonusAttack) implements Equipment { }

***


_Una nuova regola di danno_

Si implementa `DamageCalculator` (per esempio con resistenze o armature) e la si passa a
`BasicAttack` in `GameConfig`.

***


_Una nuova azione di combattimento (magia, difesa, fuga)_

Si implementa `CombatAction`. `CombatSystem.playTurn` accetta già qualsiasi azione.
Oggi `GameSession` ne riceve una sola dal costruttore: per offrire più azioni al
giocatore si aggiunge a `GameSession.fight` un parametro `CombatAction` e un pulsante
nell'interfaccia.

***

_Un nuovo sistema di salvataggio_

Si implementa `GameRepository` (database, cloud, più slot) e la si sceglie in
`GameConfig`.

***

_Una nuova interfaccia (web, mobile)_

Nessuna classe fuori da `ui` importa JavaFX. Una nuova interfaccia crea la sessione con
`GameConfig.createSession()` e usa i metodi di `GameSession` (`fight`, `save`, `load`,
`newGame`, `getPlayer`, `getEnemy`, `getState`). Gli esiti dei turni arrivano come
`BattleResult` e `AttackReport`, indipendenti da come si mostrano.