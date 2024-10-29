La mod aggiunge diversi comandi, utili per debuggare le sue funzioni o alternativi 
a comandi vanilla con compatibilità aggiunta per funzionalità della mod.

### Gmaster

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

### Glocate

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

### Gplace

`/gplace <structure> x y z [rotation=random] [usesY=true]`

Simile a `/place structure <structure> x y z`, ma permette di specificare parametri aggiuntivi.
`rotation` indica la rotazione della struttura, mentre `usesY` permette di piazzare a esattamente alla y
specificata. Inoltre, le strutture saranno piazzate esattamente alle x e y specificate, invece di dipendere solo
dal chunk come con `/place`.

Se usato su strutture non della mod, questo comando sarà uguale a `/place`.

## Booktemplate

- `/booktemplate @p idlibro`

  Fornisce al giocatore specificato un libro contenente il [template libro](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Datapack) specificato. Se l'id contiene caratteri speciali (come ad esempio "/") va messo tra virgolette.

- `/booktemplate list`

  Elenca gli ID di tutti i template libro disponibili.

<details>
<summary>Gtemplate</summary>
Da sostituire a booktemplate quando si rilascia l'aggiornamento:

- `/gtemplate [book|sign] @p idTemplate`

  Fornisce al giocatore specificato un libro/cartello contenente il [template](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Datapack) specificato. Se l'id contiene caratteri speciali (come ad esempio "/") va messo tra virgolette.

- `/gtemplate [book|sign] list`

  Elenca gli ID di tutti i template libro/cartello disponibili.
</details>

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


### Gquest [SPOILER]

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

- `/gquest <ent @e|researcher> back`

  Riporta la quest allo stage precedente.
</details>