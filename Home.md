📘 Welcome to the rpg130130 wiki!


📌 1. Obiettivo del progetto

L’obiettivo del progetto è la realizzazione di un’applicazione Java che implementi un Gioco di Ruolo (RPG) con:

- interfaccia grafica
- logica di gioco separata
- gestione dello stato
- persistenza dei dati

Particolare attenzione è stata data a:

- modularità
- separazione delle responsabilità
- estendibilità futura

---

🎮 2. Descrizione del sistema

L’applicazione permette all’utente di controllare un Player e affrontare un Enemy in un sistema di combattimento a turni semplificato.

Ogni turno:

- il Player attacca
- se il nemico è vivo → contrattacca

L’interazione avviene tramite UI JavaFX con:

- immagini
- log testuale
- barre HP
- bottoni di controllo

---

🧱 3. Architettura (Design del sistema)

Il progetto segue un’architettura layered e modulare, suddivisa in package:

- combat → logica di gioco
- item → sistema inventario
- model → entità di dominio
- persistence → gestione dati
- ui → interfaccia utente

👉 Questa separazione è fondamentale per:

- mantenere il codice pulito
- facilitare modifiche future
- rispettare i principi SOLID

---

🖥 4. Interfaccia grafica (UI)

Classe: GameUI

Responsabilità:

- inizializzare l’interfaccia JavaFX
- gestire eventi utente
- aggiornare lo stato visivo

Componenti principali:

- ImageView → player e nemico
- Label → nomi e HP
- ProgressBar → barre vita
- TextArea → battle log
- Button → azioni (Combatti, Salva, Carica, New Game)

👉 La UI NON contiene logica complessa di dominio (solo orchestrazione)

---

🧠 5. Modello di dominio

Classe: Player

Responsabilità:

- mantenere stato del giocatore
- gestire HP
- gestire attacco
- gestire inventario

Metodo chiave:

public int getAttack() {
    return attack + inventory.getTotalBonus();
}

👉 L’attacco è dinamico → dipende dagli oggetti

Classe: Enemy

Responsabilità:

- rappresentare il nemico
- gestire HP e attacco

---

⚔️ 6. Sistema di combattimento

Classe: CombatSystem

Responsabilità:

gestire la logica di combattimento

Caratteristiche:

- completamente separato dalla UI
- riutilizzabile
- testabile indipendentemente

👉 Anche se nella UI è stata semplificata la logica, questa classe rappresenta una separazione concettuale corretta

---

🎒 7. Sistema di inventario

Classe: Item

rappresenta un oggetto
fornisce bonus attacco

Classe: Inventory

Responsabilità:

- contenere gli oggetti
- calcolare bonus totale

public int getTotalBonus() {
    int total = 0;
    for (Item item : items) {
        total += item.getBonusAttack();
    }
    return total;
}

👉 Sistema già pronto per estensioni (armi, oggetti rari, ecc.)

---

💾 8. Persistenza dei dati
Interfaccia: GameRepository

Definisce:

- save(Player)
- load()

Classe: FileGameRepository

Responsabilità:

- serializzazione JSON
- gestione file

Tecnologia:

Gson

👉 Vantaggi:

- formato leggibile
- facilmente estendibile
- indipendente dalla UI

---

🔄 9. Flusso di esecuzione

- Avvio applicazione
- Creazione Player e Enemy
- UI inizializzata
- Azioni possibili:
1. Combatti
2. Salva
3. Carica
4. New Game
5. Aggiornamento stato:
6. HP
7. log
8. progress bar
9. Fine partita

---

🧠 10. Principi SOLID (analisi tecnica)

✔ Single Responsibility

Ogni classe ha una responsabilità ben definita

✔ Open/Closed

Il sistema è estendibile senza modifiche:

- nuovi nemici
. nuovi item
- nuovi repository

✔ Liskov

Nessuna violazione (assenza di gerarchie problematiche)

✔ Interface Segregation

GameRepository è minimale e pulita

---

🚀 11. Estendibilità futura

Il sistema è progettato per supportare:

- nuovi tipi di nemici
- sistema di livelli
- abilità speciali
- armi avanzate
. multiplayer
- porting mobile/web

👉 Struttura già pronta per crescere

---

⚙️ 12. Tecnologie
- Java 21 (LTS)
- JavaFX
- Gradle
- Gson

---

🛠 13. Build ed esecuzione
./gradlew build
./gradlew run

🤖 14. Uso dell’AI

L’AI è stata utilizzata per:

- progettazione architettura
- debugging
- miglioramento UI
- revisione principi SOLID
- scrittura documentazione

👉 Utilizzo consapevole come supporto, non sostituzione

---

📌 15. Considerazioni progettuali

Il progetto è stato sviluppato con attenzione a:

separazione tra UI e logica
modularità
leggibilità del codice
facilità di manutenzione

---

🏁 16. Conclusione

Il sistema rappresenta una base solida per un RPG, progettata per:

essere estesa facilmente
mantenere il codice pulito
rispettare le buone pratiche di progettazione.