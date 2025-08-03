La mod permette di personalizzare diversi suoi contenuti tramite datapack, oltre ai dati e gli asset che seguono il formato vanilla (strutture, impostazioni di worldgen, texture e così via, si possono reperire dai file della mod).

Nella pagina delle [Release](https://github.com/filloax/ruins-of-growsseth/releases/latest/) è possibile trovare un datapack di esempio contenente i dati personalizzati della mod per ogni release (è il file `Reference Datapack.zip`).

**La documentazione datapack in italiano non è più supportata, per documentazione aggiornata guardate la versione [inglese](https://github.com/filloax/ruins-of-growsseth/wiki/EN-%E2%80%90-Datapack).**

---

<details>
<summary>Mostra documentazione obsoleta</summary>

## Lingua server

In generale, sia per i [dialoghi del ricercatore](#dialoghi-del-ricercatore) sia per i [libri](#template-libri) e ̀[cartelli](#template-cartelli) delle strutture i dati sono divisi in cartelle per lingua, permettendo di scegliere una lingua anche per contenuti che normalmente non dipenderebbero dalla lingua di gioco essendo i loro testi codificati nei vari dati del livello.

Questa lingua dipende dall'opzione `serverLanguage` nel config principale della mod, e come dice il nome dell'impostazione è uguale in tutto il server, e non dipendente dalla lingua dei singoli giocatori, essendo il testo codificato dentro ai ricercatori/libri/ecc.

## Dialoghi del ricercatore

Tutti i dialoghi del ricercatore sono inseriti tramite dati. Si trovano nella cartella *data/<minecraft/growsseth/ecc>/growsseth_researcher_dialogue/*, e sono in formato jsonc (json con commenti permessi). (In futuro se verranno aggiunti altri NPC verrà cambiata la cartella).

Ogni file ha una struttura del genere:

```jsonc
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

Gli eventi possono essere uno tra i seguenti, al momento della scrittura (15 Agosto 2024):

#### Eventi - Generali

| Evento                   | Descrizione                                                                            | Parametro       |
| :----------------------- | :------------------------------------------------------------------------------------- | --------------- |
| **playerArrive**         | Arrivo del giocatore entro range dell'NPC.                                             |                 |
| **playerArriveNight**    | Come **playerArrive**, ma di notte (prioritario).                                      |                 |
| **playerLeave**          | Uscita del giocatore da range e vista dell'NPC.                                        |                 |
| **playerLeaveNight**     | Come **playerLeave**, ma di notte (prioritario).                                       |                 |
| **playerArriveSoon**     | Arrivo del giocatore entro 10 secondi dall'ultimo saluto (prioritario).                |                 |
| **playerLeaveSoon**      | Uscita del giocatore dal range dopo un  **playerArriveSoon**.                          |                 |
| **playerArriveLongTime** | Arrivo del giocatore oltre 6 ore (in tempo di gioco) dall'ultimo saluto (prioritario). |                 |
| **playerArriveNewLocation** | Primo arrivo del giocatore ad una nuova tenda. |                 |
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
| **makeMess**                  | Rottura blocchi "utili" per il ricercatore (scrittura, cartografia).             |           |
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

Il seguente evento è spoiler sulla quest del ricercatore:
<details>
  <summary>Mostra spoiler</summary>

| Evento                        | Descrizione                                                                           |
| :---------------------------- | :------------------------------------------------------------------------------------ |
| **borrowDonkeyHealed**        | Asino preso in prestito dopo aver curato il ricercatore alla fine della quest.        |
</details>

#### Evento Shared

`shared` è speciale, e contiene dialoghi che possono essere riutilizzati nell'elenco dei dialoghi degli eventi in questo modo:

```jsonc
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

I dialoghi sono rappresentati nei file di dialoghi e, se inviati da [Egobalego at Home](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Modalit%C3%A0-Gamemaster), da oggetti JSON con questo formato:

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
    "afterRepeatsMin": int, // Numero minimo di trigger dell'evento affinchè il dialogo possa essere riprodotto
    "afterRepeatsMax": int, // Come sopra, ma numero massimo
    "afterCloseRepeatsMin": // Numero minimo di trigger event entro un periodo di tempo breve affinchè il dialogo possa essere riprodotto
    "afterCloseRepeatsMax": // Come sopra, ma numero massimo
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
"content": "LINEE\nSEPARATE DA\nANDATE A CAPO"
"content": {
    "content": "SINGOLA LINEA CON PARAMETRI",
    "duration": 2.0 // seconds
}
"content": [
    "LINEA SEMPLICE",
    {
        "content": "LINEA CON PARAMETRI, SI POSSONO MISCHIARE",
        "duration": 1.0
    }
]
```

Il campo `data` è pensato nel caso in cui si aggiungeranno altri NPC con dialoghi, per essere usato per cose specifiche di quell'NPC. Al momento per il ricercatore può contenere:

#### `data`: Ricercatore

```jsonc
"data": {
    "sound": "angry"/"none", // Se impostato, usa il suono del villager arrabbiato o nessun suono rispettivamente invece del suono default quando parla
    "madeMess": true, // Se impostato, usa il dialogo solo se il ricercatore è arrabbiato per la rottura di blocchi della tenda
    "singleOnly": true, // Se impostato, usa il dialogo solo in modalità Ricercatore Singolo
}
```

Come sopra, una DialogueEntry può contenere anche solo il campo `id`; in tal caso, il dialogo userà il dialogo shared con lo stesso id se presente (o verrà lanciato un errore in caso contrario).

### Scambi del ricercatore

Gli scambi del ricercatore sono anche essi definiti tramite JSON.  Si trovano nella cartella *data/<minecraft/growsseth/ecc>/growsseth_researcher_trades/<en_us/it_it>/*, e sono in formato jsonc (json con commenti permessi).

Ogni file può contenere oggetti Trade in varie liste e sottoliste con significato diverso, spiegato in seguito e mostrato nel file di esempio.

```jsonc
{
    // Scambi sempre presenti nella lista in modalità casuale
    "fixedTradesWhenRandom": [ ... ],
    // Scambi sbloccati quando è "disponibile" una struttura dal ricercatore.
    // Principalmente mappe, ma anche per esempio il dizionario di enchantese
    "beforeStructure": {
        "nomestruttura": [ ... ],
        "nomestruttura2": [ ... ],
    },
    // Scambi sbloccati dopo aver trovato una struttura, SOLO in modalità progresso
    "progressAfterStructure": { <come beforeStructure> },
    // Scambi sbloccati dopo aver trovato una struttura, SOLO in modalità casuale.
    // Viene scelto un numero tra questi scambi in base al config, e tra di essi sono
    // scelti casualmente.
    "progressAfterStructureRandom": { <come beforeStructure> },
    // Scambi possibili in modalità casuale, numero scelto in base a config
    "randomPool": [ ... ],
    // Scambi sbloccati in modalità GM quando le strutture specificate sono attive
    "unlockableByRemoteStructure": { <come beforeStructure> },
    // Scambi sbloccati in modalità GM quando gli eventi specificati sono attivi
    "unlockableByRemoteEvent": { <come beforeStructure> },
}
```

Per "modalità progresso", "modalità casuale" e "modalità GM" si intendono le opzioni della mod *singleResearcher*, 
*singleResearcherProgressTrades* e *webTrades*, spiegate nel [config](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Configurazione).

#### Formato Trade

Rappresenta un singolo scambio.

```jsonc
{
    "gives": { //output
        TradeItemEntry
    },
    "wants": [ //input, 1 o 2 entry
        TradeItemEntry,
        TradeItemEntry
    ],
    "priority": 50, // opzionale, default 0, più è alto e più va in alto nella lista
    "noNotification": false, // opzionale, default false, se true non notifica il nuovo scambio
    "replace": false, // opzionale, default false, se true sostituisce altri scambi a priorità più bassa che offrono lo stesso oggetto
    "maxUses": 1, // opzionale, default 1, massimo uso di usi per questo scambio, refreshati in base a impostazioni (ignorato e sempre infiniti per scambi fatti tramite game-master/web)
    "randomWeight": 1.0, // "peso" dello scambio se presente in una lista di scambi scelti casualmente (più alto = più probabile)
}
```

#### Formato TradeItemEntry

Oggetti usati negli scambi.

```jsonc
{
    "id": "minecraft:stick", // id oggetto dal gioco
    "amount": 5, // opzionale, default 1
    "map": TradeMapInfo, // opzionale, richiede oggetto minecraft:filled_map o growsseth:ruins_map, dati della mappa
    "mapPool": [ // opzionale, come sopra ma più dati di mappa tra cui scegliere casualmente
        TradeMapInfo,
        TradeMapInfo...
    ],
    "bookId": "enchantment_dictionary", // opzionale, id diario se si vuole vendere uno dei libri template configurati, l'oggetto deve essere un libro scrivibile o scritto
}
```

BookId fa riferimento ai [template dei libri](#template-libri) spiegati nella sezione successiva..

#### Formato TradeMapInfo

Dati per le mappe negli scambi

```jsonc
{
    "structure": "#minecraft:stronghold", // ID o #tag della struttura da cercare, e usato per determinare icona mappa
    "name": "Mappa per guida", // Nome visualizzato
    "description": [ // opzionale, può anche essere singola stringa invece di lista di stringhe
        "Riga 1",
        "Riga 2",
    ],
    "x": 535, // opzionale, coordinata x a cui puntare (altrimenti cerca una struttura con l'ID corrispondente nella worldgen)
    "z": 535, // come sopra, per la coordinata z
    // opzionale, ID dello spawn fisso della struttura a cui puntare (per esempio, le strutture prefissate tramite sito o in modalità Growsseth)
    "fixedStructureId": "growsseth:researcher_tent", 
    // Opzionale, 1 o più ID di elementi jigsaw che la struttura deve contenere per essere trovata
    // Per esempio, case specifiche dei villaggi
    "searchForJigsawIds": [
        "growsseth:village/desert/desert_golem_house",
        "growsseth:village/desert/desert_golem_house_zombie"
    ],
    "scale": 3, // opzionale, default 3, scala mappa
    // Opzionale, icona da usare invece di quella della struttura
    // Trovate le icone vanilla sulla wiki: https://minecraft.wiki/w/Map#Map_icons
    // E quelle di growsseth nella sotto-sezione che segue
   "overrideMapIcon": "growsseth:icon_golem_house", 
}
```

Per le mappe serve almeno un metodo per ottenere la posizione. La logica è la seguente:

- Se `x` e `z` sono specificate, viene usata quella posizione
- Se `fixedStructureId` è specificato e tra le strutture "fissate" (sito/modalità Growsseth) è presente una struttura
corrispondente, viene usata quella posizione
- Altrimenti, viene cercata una struttura corrispondente a `structure` (e eventuali condizioni come `searchForJigsawIds`), e se non trovata 
la mappa non è vendibile.

#### ID Icone Growsseth

ID icone di mappa di Growsseth, usati per `overrideMapIcon` nelle mappe.

| ID |  
| :--------|
| "growsseth:icon_beekeeper_house" |
| "growsseth:icon_cave_camp" |
| "growsseth:icon_golem_house" |
| "growsseth:icon_enchant_tower" |
| "growsseth:icon_forge" |
| "growsseth:icon_conduit_ruins" |
| "growsseth:icon_conduit_church" |
| "growsseth:icon_noteblock_lab" |

## Template

I testi contenuti nelle strutture e in alcune feature della mod (diari del ricercatore, alcuni scambi) sono anche essi configurati tramite datapack, principalmente per modificarli con più semplicità e permettere la localizzazione in più lingue in testi che altrimenti sarebbero fissi in quanto codificati nelle strutture.

### Template Libri

I template libri sono situati nella cartella *data/<minecraft/growsseth/ecc>/growsseth_templates/book/<en_us/it_it>/*. I template possono essere piazzati in sottocartelle, e le cartelle *researcher_diary* e *structures* sono usate in modo speciale dalla mod.

In generale un template può essere collaudato con il comando `/booktemplate @p <ID>`, dove <ID> dipende al percorso. Per esempio, un template collocato in *data/growsseth/growsseth_templates/book/en_us/researcher_diary/golem_house.json* può essere ottenuto con `/booktemplate @p growsseth:researcher_diary/golem_house`. Si può usare anche `/booktemplate list` per ottenere un elenco dei template disponibili.

La cartella **researcher_diary** viene usata per generare i diari che il Ricercatore piazza sul suo leggio quando un giocatore torna dall'aver scoperto una struttura. Il nome del file deve corrispondere al percorso del tag di una struttura della mod (per esempio, `#growsseth:abandoned_forge` diventa `abandoned_forge.json`), e il diario verrà piazzato dopo che il giocatore trova una struttura nel tag.

La cartella **structures** viene usata per i libri dentro le strutture. Se viene piazzato un libro contenente solo una pagina, il cui testo inizia con **%%TEMPLATE%%**, verrà usato il resto della pagina come id del libro dentro la cartella. Pere sempio, piazzare in una cassa di una struttura un libro la cui unica pagina contiene *%%TEMPLATE%% enchant_tower* trasformerà il libro con il contenuto di *structures/enchant_tower.json*.

Un file libro ha il formato seguente:

```jsonc
{
    "name": "Diario bruciato", // Titolo, obbligatorio per libri firmati
    "author": "Mario", // Autore, default a ??? se non impostato in libro firmato
    "pages": [
        // Testo semplice
        "Ciao, questa è una pagina\nCosì sono andato a capo!",
        
        // Testo complesso, usa il formato testo JSON di MC:
        // https://minecraft.wiki/w/Raw_JSON_text_format
        {
            "type": "component",
            // Dopo content va il testo complesso.
            // Può essere un oggetto JSON o una lista JSON, seguite il formato della wiki!
            "content": [
                {
                    "text": "Che strana scritta:\n\n\""
                },
                { "text": "Questo testo è in enchantese!", "font": "minecraft:alt" },
                { "text": "\"\n\nStrana eh?" }
            ]
        },
    ]
}
```

### Template Cartelli

I template cartelli sono situati nella cartella *data/<minecraft/growsseth/ecc>/growsseth_templates/sign/<en_us/it_it>/*. Sono supportati sia i cartelli normali che le insegne.

Per impostare un template in un cartello di una struttura bisogna mettere **%TEMPLATE%** (è diverso dai libri per starci nelle insegne) nella prima riga della faccia o delle facce in cui lo si vuole inserire, e l'id nelle righe seguenti (se su più righe vengono concatenate per formare l'id completo).

L'ordine di lettura dell'id va dalla seconda alla quarta riga, quindi, per esempio, un cartello con le seguenti righe sul retro:
```
"%TEMPLATE%"
""
"church_"
"1"
```
caricherà il template "church_1" sul retro del cartello quando la struttura verrà generata.

I template hanno il formato seguente:

```jsonc
{
    "entries": [
        // Testo semplice
        "Prova 1",
        // Riga vuota
        "",
        // Testo complesso, come per i libri usa il formato testo JSON di MC:
        {
            "type": "component",
            "content": {"font":"minecraft:alt", "text":"Enchantese"}
        }
        // La riga restante rimarrà vuota
    ],
    "glowing": true,    // Se presente, la faccia del cartello avrà l'effetto di bioluminescenza
    "color": "red"      // Il colore del testo nella faccia del cartello (se assente sarà nero), i colori disponibili sono:
                        // "white", "orange", "magenta", "light_blue", "yellow", "lime", "pink", "gray", "light_gray", "cyan", "purple", "blue", "brown", "green", "red", "black"
}
```

Nota: se si vuole rendere i cartelli non modificabili bisognerà incerarli ingame a mano prima di salvare la struttura.

</details>