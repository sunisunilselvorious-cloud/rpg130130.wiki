****Uso dell'AI****

Dichiarazione dell'uso di strumenti di AI nella realizzazione del progetto.

***


_Strumenti_

- ChatGPT: prima versione del progetto.
- Claude (Anthropic): riscrittura del progetto.

***


_Scopo dell'uso_

**Prima versione (ChatGPT):** 

supporto alla progettazione dell'architettura, suggerimenti sui principi SOLID e sul Clean Code, debug e miglioramento del codice, supporto alla scrittura della documentazione.

**Seconda versione (Claude):**

- analisi del feedback del docente e traduzione di ogni rilievo in un intervento sul codice, con un ordine di priorità;
- proposta dell'architettura attuale (`GameCharacter`, gerarchia degli oggetti,`CombatAction` e `DamageCalculator`, `GameSession`, `GameConfig`, `PlayerSnapshot`);
- scrittura del codice delle classi e dei test, che ho poi inserito nel progetto;
- aiuto nel risolvere errori incontrati (posizione dei package, formato del vecchio`save.json`, comandi Git);
- bozza della documentazione (README e Wiki), che ho rivisto.

***


_Cose fatte senza IA_

- creazione dei file e dei package nel progetto, copiando e adattando il codice proposto;
- compilazione, esecuzione e collaudo del gioco e dei test dopo ogni passo;
- individuazione e correzione dei problemi che emergevano (per esempio il salvataggio vecchio che faceva partire l'eroe con 0 HP);
- esecuzione dei commit su Git, uno per ogni passo del refactoring, e il push su GitHub;
- verifica della compilazione del progetto ed esecuzione con `./gradlew build` e `./gradlew run`.

***


_Limiti_

Il codice generato dall'AI è stato letto, provato e committato, ma non scritto
integralmente da zero. Le scelte progettuali proposte sono spiegate nella pagina
"Scelte progettuali e limiti".