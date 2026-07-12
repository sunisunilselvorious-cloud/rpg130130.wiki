📘 Welcome to the rpg130130 Wiki


📌 1. Obiettivo del progetto

L’obiettivo del progetto è la realizzazione di un’applicazione Java che implementi un semplice Gioco di Ruolo (RPG), dotato di interfaccia grafica, logica di gioco separata e meccanismi di gestione dello stato e della persistenza dei dati.

Durante lo sviluppo è stata posta particolare attenzione alla modularità del sistema, alla separazione delle responsabilità tra le componenti e alla possibilità di estendere facilmente il progetto in futuro.

🎮 2. Descrizione del sistema

L’applicazione consente all’utente di controllare un Player e affrontare un Enemy in un sistema di combattimento a turni semplificato.

Ad ogni turno, il Player attacca il nemico; se quest’ultimo è ancora in vita, contrattacca. Il combattimento continua fino alla sconfitta di uno dei due.

L’interazione avviene tramite un’interfaccia grafica realizzata con JavaFX, che include immagini dei personaggi, un log testuale degli eventi, barre dei punti vita (HP) e bottoni per il controllo delle azioni (combattimento, salvataggio, caricamento e reset della partita).

🧱 3. Architettura del sistema

Il progetto è organizzato secondo un’architettura modulare suddivisa in package, ognuno con responsabilità ben definite:

- combat → logica di gioco
- item → sistema inventario
- model → entità di dominio
- persistence → gestione dati
- ui → interfaccia utente

Questa suddivisione consente di mantenere il codice pulito, migliorare la manutenibilità e facilitare l’introduzione di nuove funzionalità senza impattare le componenti esistenti.

---

🖥 4. Interfaccia grafica (UI)

La classe principale dell’interfaccia è GameUI, responsabile dell’inizializzazione della scena JavaFX, della gestione degli eventi utente e dell’aggiornamento dello stato visivo.

L’interfaccia include diversi componenti grafici, tra cui immagini dei personaggi (ImageView), etichette per i nomi e i punti vita (Label), barre di avanzamento (ProgressBar), un’area testuale per il log (TextArea) e bottoni per le azioni principali.

La UI ha il ruolo di orchestrare le operazioni, evitando di contenere logica di dominio complessa, che è invece delegata alle altre componenti del sistema.

---

🧠 5. Modello di dominio

Le entità principali del sistema sono Player ed Enemy.

La classe Player gestisce lo stato del giocatore, inclusi i punti vita, l’attacco e l’inventario. L’attacco è calcolato dinamicamente tenendo conto dei bonus forniti dagli oggetti presenti nell’inventario.

La classe Enemy rappresenta il nemico e gestisce le informazioni relative ai punti vita e alla capacità di attacco.

Questa separazione consente di mantenere chiara la logica del dominio e facilita eventuali estensioni.

---

⚔️ 6. Sistema di combattimento

La logica di combattimento è incapsulata nella classe CombatSystem, progettata per essere indipendente dall’interfaccia grafica.

Questa scelta permette di rendere il sistema riutilizzabile e facilmente testabile. Anche se nella UI è presente una versione semplificata della logica, la presenza di questa classe rappresenta una corretta separazione concettuale tra interfaccia e logica di gioco.

---

🎒 7. Sistema di inventario

Il sistema di inventario è composto dalle classi Item e Inventory.

Un Item rappresenta un oggetto che fornisce un bonus all’attacco, mentre Inventory gestisce la collezione degli oggetti e il calcolo del bonus totale.

Questa struttura consente di estendere facilmente il sistema aggiungendo nuovi tipi di oggetti o meccaniche più avanzate.

---

💾 8. Persistenza dei dati

La persistenza è gestita tramite l’interfaccia GameRepository, che definisce le operazioni di salvataggio e caricamento del Player.

L’implementazione concreta FileGameRepository utilizza la libreria Gson per serializzare e deserializzare i dati in formato JSON.

Questo approccio permette di mantenere separata la logica di persistenza dal resto dell’applicazione e rende il sistema facilmente estendibile (ad esempio con database o altri formati).

---

🔄 9. Flusso di esecuzione

All’avvio dell’applicazione vengono creati il Player e l’Enemy e viene inizializzata l’interfaccia grafica.

L’utente può quindi interagire tramite diverse azioni: combattere, salvare la partita, caricare uno stato precedente o iniziare una nuova partita.

Ad ogni interazione, l’interfaccia aggiorna lo stato visuale, mostrando le variazioni dei punti vita, il log degli eventi e le barre di progresso.

---

🧠 10. Principi SOLID

Il progetto segue i principali principi SOLID.

Il principio di Single Responsibility è rispettato, in quanto ogni classe ha una responsabilità ben definita.
Il principio Open/Closed è garantito dalla possibilità di estendere il sistema (nuovi nemici, oggetti o repository) senza modificare il codice esistente.
Il principio di Interface Segregation è rispettato grazie all’interfaccia GameRepository, semplice e focalizzata.

Il principio di Dependency Inversion è parzialmente applicato e può essere ulteriormente migliorato utilizzando direttamente l’interfaccia invece dell’implementazione concreta.

---

🚀 11. Estendibilità futura

Il sistema è progettato per supportare facilmente future estensioni, come l’introduzione di nuovi nemici, sistemi di livelli, abilità speciali, armi avanzate o modalità multiplayer.

Inoltre, grazie alla separazione tra interfaccia e logica di dominio, è possibile integrare in futuro versioni web o mobile senza modificare la logica principale del gioco.

---

⚙️ 12. Tecnologie utilizzate

Il progetto è sviluppato utilizzando:

Java 21 (LTS)
JavaFX per l’interfaccia grafica
Gradle per il build system
Gson per la gestione della persistenza

---

🛠 13. Build ed esecuzione

L’applicazione può essere compilata ed eseguita tramite Gradle utilizzando i seguenti comandi:

./gradlew build
./gradlew run

---

🤖 14. Uso dell’AI

Durante lo sviluppo sono stati utilizzati strumenti di intelligenza artificiale come supporto per la progettazione architetturale, il debugging, il miglioramento dell’interfaccia e la revisione dei principi di progettazione.

L’AI è stata utilizzata come strumento di supporto e non come sostituto del processo di sviluppo.

---

📌 15. Considerazioni progettuali

Il progetto è stato sviluppato con particolare attenzione alla separazione tra interfaccia e logica di dominio, alla modularità, alla leggibilità del codice e alla facilità di manutenzione.

---

🏁 16. Conclusione

Il sistema rappresenta una base solida per un gioco di ruolo, progettata per essere facilmente estesa, mantenere un codice pulito e rispettare le buone pratiche di progettazione software.