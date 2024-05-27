La mod permette di personalizzare diversi suoi contenuti tramite datapack, oltre ai dati vanilla come strutture, generazione di strutture, ecc. (Visionabili nella mod). [Qua](#INSERIRE LINK) è possibile trovare un datapack di esempio contenente i dati personalizati della mod.

## Lingua server

In generale, sia per i [dialoghi del ricercatore](#dialoghi-del-ricercatore) sia per i [libri delle strutture](#template-libri) i dati sono divisi in cartelle per lingua, permettendo di scegliere una lingua anche per contenuti che normalmente non dipenderebbero dalla lingua di gioco essendo i loro testi codificati nei vari dati del livello. 

Questa lingua dipende dall'opzione `serverLanguage` nel config principale della mod, e come dice il nome dell'impostazione è uguale in tutto il server, e non dipendente dalla lingua dei singoli giocatori, essendo il testo codificato dentro ai ricercatori/libri/ecc.

## Dialoghi del ricercatore

Tutti i dialoghi del ricercatore sono inseriti tramite dati. Si trovano nella cartella *data/<minecraft/growsseth/ecc>/growsseth_researcher_dialogue/<en_us/it_it>/*, e sono in formato jsonc (json con commenti permessi). (In futuro se verranno aggiunti altri NPC verrà cambiata la cartella).

Ogni file ha una struttura del genere:

```json
{
    "shared": [
        DialogueEntry,
        DialogueEntry...
    ],
    "<evento 1>": [
        DialogueEntry,
        DialogueEntry...
    ],
    "<evento 2>": [
        DialogueEntry,
        DialogueEntry...
    ],
    ...
}
```

Ogni evento può essere uno degli eventi in [Eventi dialogo](#eventi-dialogo), mentre shared è un possibile evento speciale usato per definire dialoghi che potranno essere riutilizzati in più eventi (vedi [Evento Shared](#evento-shared) o [Formato DialogueEntry](#formato-dialogueentry)).

### Eventi dialogo

Gli eventi possono essere uno tra i seguenti, al momento della scrittura (27 mag 2024):

#### Eventi - Generali

| Evento                   | Descrizione                                                                            | Parametro       |
| :----------------------- | :------------------------------------------------------------------------------------- | --------------- |
| **playerArrive**         | Arrivo del giocatore entro range dell'NPC.                                             |                 |
| **playerArriveNight**    | Come **playerArrive**, ma di notte (prioritario).                                      |                 |
| **playerLeave**          | Uscita del giocatore in range e vista dell'NPC.                                        |                 |
| **playerLeaveNight**     | Come **playerLeave**, ma di notte (prioritario).                                       |                 |
| **playerArriveSoon**     | Arrivo del giocatore entro 10 secondi dall'ultimo saluto (prioritario).                |                 |
| **playerLeaveSoon**      | Uscita del giocatore dal range dopo un  **playerArriveSoon**.                          |                 |
| **playerArriveLongTime** | Arrivo del giocatore oltre 6 ore (in tempo di gioco) dall'ultimo saluto (prioritario). |                 |
| **tickNearPlayer**       | Triggera appena il giocatore sia vicino all'NPC, anche se già salutato.                |                 |
| **hitByPlayer**          | Dopo essere colpito dal giocatore.                                                     |                 |
| **lowHealth**            | Quando la vita scende sotto un tot.                                                    |                 |
| **death**                | Alla morte.                                                                            |                 |
| **rename**               | Dopo essere stato rinominato dal giocatore.                                            | Nome nuovo.     |
| **playerAdvancement**    | Un giocatore ottiene un advancement entro il range.                                    | Id advancement. |
| **global**               | Dialoghi che si attivano in *ogni* evento (usare in casi specifici).                   |                 |

#### Eventi - Ricercatore

| Evento                        | Descrizione                                                                      | Parametro |
| :---------------------------- | :------------------------------------------------------------------------------- | --------- |
| **makeMess**                  | Rottura blocchi "utili" per il ricercatore (lavoro, cartografia).                |           |
| **fixMess**                   | Riparati i blocchi rotti da **makeMess**                                         |           |
| **refuseTrade**               | Tentativo di scambio quando il ricercatore è arrabbiato e lo rifiuta.            |           |
| **breakTent**                 | Rottura di blocchi della tenda di poco valore.                                   |           |
| **borrowDonkey**              | Asino preso in prestito.                                                         |           |
| **returnDonkey**              | Asino restituito.                                                                |           |
| **exploreCellar**             | Giocatore entra nella zona segreta nello scantinato.                             |           |
| **exitCellar**                | Giocatore esce dallo scantinato.                                                 |           |
| **hitByPlayerImmortal**       | Come hitByPlayer, ma solo se il ricercatore è immortale.                         |           |
| **playerCheats**              | Quando il giocatore che sta combattendo triggera l'anticheat (se attivo).        |           |
| **killPlayer**                | Quando uccide il giocatore che lo ha aggredito.                                  |           |
| **playerArriveAfterKilled**   | Come playerArrive, ma solo una volta all'arrivo di un giocatore che ha ucciso.   |           |

#### Evento Shared

`shared` è speciale, e contiene dialoghi che possono essere riutilizzati nell'elenco dei dialoghi degli eventi in questo modo:

```json
"shared": [
    {
        "id": "shared-dialogue-id",
        "content": "Hello!"
    }
],
"<event>": [
    ...
    {
        "id": "shared-dialogue-id",
    },
    ...
]
```
Principalmente utile per dialoghi riutilizzati in più eventi per coprire più trigger.

### Formato DialogueEntry

I dialoghi sono rappresentati nei file di dialoghi e se inviati da EgoBalego da oggetti JSON, con questo formato.

```jsonc
{
    // Campi richiesti
    "content": list | string | object, // vedi sotto
    
    // Campi richiesti solo se si usa il campo useLimit, o per dialoghi shared
    "id": string,

    // Campi opzionali [e eventuali valori default]
    "immediate": true/false, // Attiva il dialogo immediatamente, saltando eventuali code
    "data": object[string, string], // Dati personalizzati utilizzabili in modo diverso da vari NPC (vedi sotto)

    // Campi opzionali, solo per file [no dialoghi remoti]
    "weight": float = 1.0, // Peso del dialogo nella scelta casuale
    "useLimit": int, // Limite di utilizzi per questo specifico dialogo
    "afterRepeatsMin": int, // Numero minimo di trigger dell'evento affinchè il dialogo possa essere riprodotto,
    "afterRepeatsMax": int, // Numero massimo di trigger dell'event affinchè il dialogo possa essere riprodotto,
    "afterCloseRepeatsMin": // Numero minimo di trigger event entro un periodo di tempo breve affinchè il dialogo possa essere riprodotto,
    "afterCloseRepeatsMax": // Numero massimo di trigger event entro un periodo di tempo breve affinchè il dialogo possa essere riprodotto,
    "requiresQuest": string, // Quest richiesta per attivare il dialogo (attualmente non necessario, avendo un npc al massimo una quest associata)
    // Quest (necessita al momento guardare la classe nel codice per vedere i valori validi di quest stage)
    "requiresQuestStage": string, // Nome dello stage della quest richiesta (per esempio, "start", "home", ecc per il Ricercatore)
    "requiresUntilQuestStage": string, // Come sopra, ma invece di richiedere lo stage disabilita il dialogo a partire da esso
    "requiresEventParam": string. // Alcuni eventi hanno un parametro associato (es. il nome in RENAME): attivati solo con questo parametro, se lasciato vuoto si attiverà con ogni parametro
    "priority": int, // Se ci sono più dialoghi attivabili, scegli solo tra quelli a priorità più alta
}
```

Il campo `content` rappresenta l'effettiva linea o linee di dialogo, e può contenere una lista, una stringa, o un oggetto, in uno di questi tre formati:

```jsonc
"content": "LINES\nSEPARATED BY\nNEWLINES"
"content": {
    "content": "SINGLE LINE WITH PARAMETERS",
    "duration": 2.0 // seconds
}
"content": [
    "SIMPLE LINE",
    {
        "content": "LINE WITH PARAMETERS, CAN MIX BOTH",
        "duration": 1.0
    }
]
```

Il campo `data` è pensato nel caso in cui si aggiugneranno altri NPC con dialoghi, per essere usato per cose specifiche di quell'NPC. Al momento per il ricercatore può contenere:

#### `data`: Ricercatore

```jsonc
"data": {
    "sound": "angry"/"none", // Se impostato, usa il suono del villager arrabbiato o nessun suono rispettivamente invece del suono default quando parla
    "madeMess": true, // Se impostato, usa il dialogo solo se il ricercatore è arrabbiato per la rottura di blocchi della tenda
    "singleOnly": true, // Se impostato, usa il dialogo solo in modalità Ricercatore Singolo
}
```

Come sopra, una DialogueEntry può contenere anche solo il campo `id`; in tal caso, il dialogo userà il dialogo shared con lo stesso id se presente (o verrà lanciato un errore in caso contrario).