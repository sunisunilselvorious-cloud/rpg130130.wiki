****Uso dell'AI****

Dichiaro l'uso di strumenti di AI nella realizzazione del progetto.

_Strumenti_

- ChatGPT: prima versione del progetto.
- Claude (Anthropic): riscrittura del progetto.

_Scopo dell'uso_

**Prima versione (ChatGPT):** 

supporto alla progettazione dell'architettura, suggerimenti sui principi SOLID e sul Clean Code, debug e miglioramento del codice, supporto alla scrittura della documentazione.

**Seconda versione (Claude):**

- analisi del feedback del docente e traduzione di ogni rilievo in un intervento sul codice, con un ordine di priorità;
- proposta dell'architettura attuale (`GameCharacter`, gerarchia degli oggetti,`CombatAction` e `DamageCalculator`, `GameSession`, `GameConfig`, `PlayerSnapshot`);
- scrittura del codice delle classi e dei test, che ho poi inserito nel progetto;
- aiuto nel risolvere errori incontrati (posizione dei package, formato del vecchio`save.json`, comandi Git);
- bozza della documentazione (README e Wiki), che ho rivisto.

_Cosa ho fatto io_

- ho creato i file e i package nel progetto, copiando e adattando il codice proposto;
- ho compilato, eseguito e provato il gioco e i test dopo ogni passo;
- ho individuato e corretto i problemi che emergevano (per esempio il salvataggio
  vecchio che faceva partire l'eroe con 0 HP);
- ho eseguito i commit su Git, uno per ogni passo del refactoring, e il push su GitHub;
- ho verificato che il progetto compili ed esegua con `./gradlew build` e `./gradlew run`.

_Limiti_

Il codice generato dall'AI è stato letto, provato e committato da me, ma non l'ho scritto
integralmente da zero. Le scelte progettuali proposte sono spiegate nella pagina
"Scelte progettuali e limiti".