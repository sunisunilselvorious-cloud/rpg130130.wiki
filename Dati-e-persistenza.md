****Dati e persistenza****

_Cosa viene salvato_

Viene salvato lo stato del 'giocatore', tramite `PlayerSnapshot`:

| Campo | Significato |
|---|---|
| `name` | Nome del personaggio |
| `maxHp` | Punti vita massimi |
| `hp` | Punti vita al momento del salvataggio |
| `attack` | Attacco base (senza bonus degli oggetti) |

Esempio di `save.json`:

    {"name":"Hero","maxHp":100,"hp":60,"attack":10}

Il file si chiama `save.json` e viene creato nella cartella da cui si avvia
l'applicazione. È escluso dal controllo di versione (`.gitignore`).

***

_Come funziona_

1. `GameSession.save()` passa il giocatore a `GameRepository.save()`.
2. `FileGameRepository` lo converte in `PlayerSnapshot` e lo scrive in JSON con Gson.
3. `GameSession.load()` chiede a `GameRepository.load()` un `Optional<Player>`.
4. Se il file non esiste, o è vecchio, vuoto o incompleto (HP massimi non validi), il
   risultato è `Optional.empty()` e l'interfaccia mostra "Nessun salvataggio trovato".
5. Dopo un caricamento il nemico riparte da zero.

***


_Perché uno snapshot_

- Il formato su disco è indipendente dal modello: cambiare `Player` non rompe i
  salvataggi, e viceversa.
- Gson non sa ricostruire un'interfaccia (come `Item`): salvare direttamente `Player`
  con l'inventario non funzionerebbe senza adattatori.
- Gli errori di lettura e scrittura diventano `UncheckedIOException`: il repository non
  stampa niente e non decide come mostrare l'errore, lo decide l'interfaccia.

***

_Cambiare sistema di persistenza_

`GameSession` dipende solo dall'interfaccia `GameRepository`. Per salvare su database o
in cloud basta una nuova implementazione, scelta in `GameConfig`. Nessun'altra classe
cambia.