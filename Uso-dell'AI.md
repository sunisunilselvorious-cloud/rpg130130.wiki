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


_Contributo personale_

- ho creato i file e i package nel progetto, copiando e adattando il codice proposto;
- ho compilato, eseguito e provato il gioco e i test dopo ogni passo;
- ho riscontrato i problemi che emergevano provando il gioco (per esempio l'eroe che
  partiva con 0 HP dopo il caricamento di un vecchio salvataggio); la diagnosi e la
  correzione le ho fatte con l'aiuto di Claude;
- ho eseguito i commit su Git, uno per ogni passo del refactoring, e il push su GitHub;
- ho verificato che il progetto compili ed esegua con `./gradlew build` e `./gradlew 

***

_Limiti_

La maggior parte del codice della versione attuale è stata scritta da Claude su mie
richieste; io l'ho letta, inserita nel progetto, adattata, provata e committata. Le
scelte progettuali proposte sono spiegate nella pagina "Scelte progettuali e limiti".