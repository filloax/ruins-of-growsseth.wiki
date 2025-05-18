La mod aggiunge diversi comandi, utili per debuggare le sue funzioni o alternativi 
a comandi vanilla con compatibilità aggiunta per funzionalità della mod.

- [Gmaster](#gmaster)
- [Glocate](#glocate)
- [Gplace](#gplace)
- [Gtemplate](#gtemplate)
- [Givestructmap](#givestructmap)
- [Gdiary](#gdiary)
- [Greset](#greset)
- [Gquest [SPOILER]](#gquest--spoiler-)
- [Gdata](#gdata)

## Gmaster

Permette a admin di un server di configurare la [modalità Gamemaster](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Modalit%C3%A0-Gamemaster), come alternativa al menu di configurazione della mod.

- `/gmaster help`

  Scrive in console questo messaggio di aiuto
  
  > Permette di configurare il server per connettersi ad una console gamemaster di Ruins of Growsseth e abilitare la *modalità gamemaster*.
  > **Assicurati di connettersi solo a fonti fidate, perché potranno eseguire comandi a distanza e altro!**
  > Per maggiori informazioni, guarda le guide della console gamemaster, e la wiki (anche in italiano) a [indirizzo]

- `/gmaster status`

  Mostra lo stato (attivo/disattivato) della modalità Gamemaster, l'URL a cui si connette, e l'orario dell'ultima comunicazione con il server.

- `/gmaster reload`

  Ricarica i dati se la modalità Gamemaster è attiva, precedentemente `/reloadremote`.

- `/gmaster enable|disable`

  Attiva e disattiva la modalità Gamemaster.

- `/gmaster url <url>`

  Imposta l'indirizzo a cui la mod si connetterà per la modalità Gamemaster.


## Glocate

- `/glocate structure <structure> [timeout] [notify=true]`

  Simile a `/locate structure <structure>`, ma permette di impostare un timeout in secondi dopo
  il quale la ricerca sarà interrotta. Inoltre, esegue in parallelo al server, senza bloccarlo come
  `/locate`. Se `notify` è impostato, allora verranno scritti in chat aggiornamenti sul progresso.

- `/glocate jigsawStructure <structure> <jigsawId> [timeout] [notify=true]`

  Come sopra, ma permette di specificare un ID per un pezzo di jigsaw da cercare. Per esempio, se si cerca
  un villaggio del deserto contenente una casa del golem, si scriverà:

  `/glocate jigsawStructure minecraft:village_desert growsseth:village/desert/desert_golem_house`

- `/glocate stop`

  Ferma esecuzioni in corso di *glocate*, nello specifico tutte quelle lanciate dal giocatore che esegue il comando.


## Gplace

`/gplace <structure> x y z [rotation=random] [usesY=true]`

Simile a `/place structure <structure> x y z`, ma permette di specificare parametri aggiuntivi.
`rotation` indica la rotazione della struttura, mentre `usesY` permette di piazzare a esattamente alla y
specificata. Inoltre, le strutture saranno piazzate esattamente alle x e y specificate, invece di dipendere solo
dal chunk come con `/place`.

Se usato su strutture non della mod, questo comando sarà uguale a `/place`.

## Gtemplate

- `/gtemplate [book|sign] @p idTemplate`

Fornisce al giocatore specificato un libro/cartello contenente il [template](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Datapack) specificato. Se l'id contiene caratteri speciali (come ad esempio "/") va messo tra virgolette.

- `/gtemplate [book|sign] list`

Elenca gli ID di tutti i template libro/cartello disponibili.


## Givestructmap

`/givestructmap @p minecraft:stronghold [minecraft:filled_map|growsseth:ruins_map]`

Fornisce al giocatore specificato una mappa che punta alla struttura/tag struttura specificato. 
Si può opzionalmente specificare l'ID dell'oggetto mappa da usare, tra i due nell'esempio.

## Gdiary

`/gdiary title "Content page 1===Content page 2"`

Se c'è un Ricercatore entro 25 blocchi, gli fa piazzare un diario sul leggio contenente il
contenuto specificato, le cui pagine sono separate dalla stringa '==='. Usa contenuto e titolo default
se non specificati.


## Greset

`/greset researcher|structures|all`

Resetta dati della mod. Se passato *researcher*, resetta tutti i dati permanenti del ricercatore 
(è consigliato di non avere Ricercatori caricati per essere sicuri del successo).
*structures* resetta il progresso nella scoperta delle strutture. *all* esegue tutte le funzioni precedenti.

L'opzione *keep_dialogue_history* della modalità *researcher* preverrà l'eliminazione della memoria dei dialoghi (utile per gamemaster che vogliono resettare il ricercatore senza che ripeta i dialoghi della quest).


## Gquest [SPOILER]

<details>
<summary>Spoiler</summary>

- `/gquest <ent @e|researcher> info`

  Mostra dati e progresso attuale della quest finale del ricercatore. 

- `researcher` usa il ricercatore più vicino come abbreviazione di '@e[type=growsseth:researcher,limit=1,sort=nearest]`.

  `/gquest <ent @e|researcher> stage <stageId>`

  Porta la quest allo stage specificato, possibilmente saltando delle fasi. Le possibilità sono:

  | Stage quest ricercatore |
  | :---------------------- |
  | start |
  | zombie |
  | healed |
  | wait |
  | home |
  | ending |

- `/gquest <ent @e|researcher> back [activate=false]`

  Riporta la quest allo stage precedente.

  Se *activate* è true, attiva il trigger "On Activate" per lo stage precedente della quest,
  per esempio spostare il ricercatore a casa nello stage "home".
</details>

## Gdata


<details>
<summary>Per sviluppatori o creatori di datapack</summary>

Utilizzato internamente, permette di convertire alcuni formati di dati utilizzati dalla mod. Necessario solo se hai creato file di dialogo prima della versione 1.2, o se preferisci scrivere file di dialogo con il testo nello stesso file, per poi dividerli successivamente.

- `/gdata dialogue extract <lang> <prefix> <filePath>`

Estrae file di dialogo contenenti testo hardcoded in due file: uno è un file di dialogo contenente chiavi di linguaggio autogenerate al posto del testo, l'altro è un file di lingua con le stesse chiavi che puntano al testo precedentemente presente in quel file.
Assume che il file specificato in <filePath> contenga testo nella lingua <lang>, e creerà un file di lingua per quella lingua con il testo risultante. <prefix> sarà aggiunto come prefisso a tutte le stringhe di linguaggio generate.

- `/gdata places extract <lang> <prefix> <filePath>`

Simile al precedente, ma per i nomi delle località nel preset del mondo Growsseth.

</details>