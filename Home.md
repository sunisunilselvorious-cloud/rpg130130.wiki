****RPG130130****

Gioco di ruolo a turni sviluppato per il corso di Metodologie di Programmazione.
Package principale: `it.unicam.cs.mpgc.rpg130130`.

***

_Pagine della Wiki_

1. Funzionalità implementate (questa pagina)
2. Responsabilità e classi
3. Dati e persistenza
4. Estensione del progetto
5. Scelte progettuali e limiti
6. Uso dell'AI

***

_Funzionalità implementate_

- Combattimento a turni tra l'eroe (Hero) e il nemico (Goblin): A ogni pressione di
  "Combatti" si gioca un turno: prima attacca l'eroe e, se il nemico è ancora vivo,
  il nemico contrattacca. Se il nemico muore con l'attacco dell'eroe, non contrattacca.
- Danno casuale: ogni attacco infligge un danno che parte dall'attacco del personaggio
  (per l'eroe è l'attacco base più i bonus degli oggetti) e vi aggiunge una variazione
  casuale intera tra -5 e +5. Con il 15% di probabilità l'attacco è un **colpo critico**
  e il danno calcolato viene raddoppiato. Il danno minimo è 1.
- Inventario iniziale: l'eroe parte con una spada (+3 attacco) e due pozioni. Le pozioni non sono ancora utilizzabili dall'interfaccia e l'inventario non viene ancora salvato.

  Esempio con l'eroe (attacco 10):

  | Tipo di colpo | Probabilità | Danno possibile |
  |---|---|---|
  | Normale | 85% | da 5 a 15 |
  | Critico | 15% | da 10 a 30 |

  Il tiro del critico è indipendente dalla variazione: sono due estrazioni casuali
  separate. I valori (±5, 15%) sono costanti di `RandomDamageCalculator`.
- Interfaccia grafica JavaFX: immagini dei personaggi, punti vita con barra grafica,
  log degli attacchi, esito della battaglia (vittoria o sconfitta).
- Salvataggio e caricamento dello stato del giocatore su file JSON.
- Nuova partita in qualsiasi momento.
- Oggetti e inventario a livello di modello: armi che aumentano l'attacco e pozioni
  che curano. Non sono ancora raggiungibili dall'interfaccia (vedere "Scelte progettuali e
  limiti").

***

_Come si esegue_

    ./gradlew build
    ./gradlew run

`build` compila il progetto ed esegue i test JUnit.

