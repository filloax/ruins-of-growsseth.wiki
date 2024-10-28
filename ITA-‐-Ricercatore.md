<div style="float: right; width: 200px; max-width: 25%">

<table>
<thead>
    <tr>
    <td colspan="2">
    <b>Ricercatore</b>
    </td>
    </tr>
</thead>


<tbody>
    <tr>
    <td colspan="2">
    <img src="https://github.com/filloax/ruins-of-growsseth/assets/3884952/f48013d6-f969-48d5-8d70-cc3436171a40" alt="Researcher talking"/>
    </td>
    </tr>
    <tr>
        <td>
        Punti vita
        </td>
        <td>
        40 (♥♥♥♥♥♥♥♥♥♥)
        </td>
    </tr>
</tbody>
</table>

</div>

Il Ricercatore è l'unica Entity aggiunta dalla mod, ed è il punto di riferimento centrale per ottenere mappe per le sue varie strutture, e altri oggetti della mod, e ha la capacità di dialogare.

Sono possibili numerose interazioni, spiegate in seguito.

Si può trovare nella [tenda del ricercatore](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Strutture#la-tenda-del-ricercatore), insieme al suo fedele asino.

Di default (in base all'impostazione [**singleResearcher**](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Configurazione)) tutti i Ricercatori nel mondo di gioco condividono la stessa memoria, per rappresentare l'idea dello stesso personaggio che si sposta.

## Scambi

Come per i normali Villager, il Ricercatore offre oggetti per smeraldi se ci si interagisce. I suoi scambi sono diversi per ogni giocatore, e dipendono da diverse [impostazioni](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Configurazione) della mod.

La modalità di scambio impatta anche sul progresso della quest del ricercatore, e per esteso della mod. Le modalità sono le seguenti:

| Modalità                  | Quest | Descrizione                                                                                                                                                                                                  |
| :------------------------ | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Progresso** *(default)* | ✔️  | Il ricercatore vende una mappa alla volta, e nuove mappe sono sbloccate per ogni struttura nuova trovata. Una scelta casuale di oggetti extra viene venduta in base alle strutture scoperte.                 |
| **Casuale**               | ❌    | Il ricercatore vende un numero fisso (configurabile) di mappe per strutture scelte a caso, più un numero fisso (configurabile) di oggetti extra casuali. Ogni istanza del ricercatore vende oggetti diversi. |
| **Progresso (Growsseth)** | ✔️  | Come Progresso, ma con un ordine fisso uguale alla serie di Cydonia. Attiva solo in modalità mondo Growsseth.
**Gamemaster** | ✔️ | Gli scambi e la quest sono controllati dal Gamemaster    

La quest menzionata è la storia della mod, e si attiverà man mano che il giocatore scopre strutture. Per altre info, andate nella [pagina spoiler](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Ricercatore-(spoiler)).

Il modo in cui la configurazione impatta sulle modalità è il seguente, in ordine di priorità:

- `webDataSync` (config. web) e `webTrades` attivo: _Gamemaster_
- Mondo Growsseth: _Progresso (Growsseth)_
- `singleResearcher` e `singleResearcherProgressTrades` attivi: _Progresso_
- `Altrimenti: _Casuale_

Se un giocatore "prende in prestito" il suo asino, aumenterà i prezzi finchè non viene riportato. Se gli vengono danneggiati gli strumenti di lavoro (leggio e tavolo), rifiuterà ogni scambio finchè non gli vengono ricostruiti.

Questa funzionalità è modificabile tramite [datapack](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Datapack).

## Comportamento

Di giorno se ne va in giro allontanandosi fino a 15 blocchi dal punto di spawn, mentre di notte torna dentro la tenda.
Grazie ai suoi stivali è in grado di risalire la neve polverosa e camminarci sopra, e il suo sguardo minaccioso tiene i creeper alla larga dalla tenda.

### Dialoghi

La particolarità principale del ricercatore, è in grado di rispondere a molti trigger con dialoghi.

<details>
<summary>Dialoghi</summary>

Il ricercatore ha numerosi dialoghi per varie situazioni, dette *eventi*. Per l'elenco completo degli eventi potete andare nella pagina [datapack](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Datapack).

Il ricercatore saluterà all'arrivo di un giocatore, all'allontanarsi e in modo diverso in base all'orario e al tempo dall'ultimo incontro. Potrebbe trovare irritante fare avanti e indietro troppo spesso. Reagirà anche a combattimenti, morte, e alcune interazioni con l'asino. Ovviamente il progresso nella storia sarà indicato anche da dialoghi speciali.

Diversi dialoghi sono unici e non ripetibili (generalmente quelli lunghi, come il primo saluto). I dialoghi più lunghi sono separati in più messaggi in chat, ognuno dei quali dà il tempo di essere letto prima di dare spazio al successivo (il tempo di lettura è configurabile). Interagire con il ricercatore mentre ha dialoghi in coda salta il messaggio corrente.

Se viene usato un nametag su di lui, il nome visualizzato nei dialoghi verrà modificato, e reagirà. Su alcuni nomi "speciali" avrà commenti particolari a riguardo...

<details>
<summary>Nomi speciali</summary>

(Not case sensitive)

- Ricercatore
- Franco
- Folgo
- Foldo
- Palle
- Sabaku
- Lucio
- Lionel
- Julius
- Nicolaos
- Wazo
- Efisio
- Ruslan
- Grumm
- Dinnerbone
- Jeb_
- Toast
- Johnny
- Manfredo
- Synergo

</details>

Questa funzionalità è modificabile tramite [datapack](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Datapack).

</details>

### Diario

Il ricercatore avrà altro da dire sulle strutture scoperte.

<details>
<summary>Diario</summary>

Ogni volta che un giocatore torna da un Ricercatore dopo aver scoperto una nuova struttura, il Ricercatore lascierà sul suo leggio un libro con del testo a riguardo. 

*Al momento funziona solo in modalità Ricercatore singolo.*

Questa funzionalità è modificabile tramite [datapack](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Datapack).

</details>

### Combattimento

Il Ricercatore non è semplicemente un mercante indifeso.

<details>
<summary>Combattimento</summary>

Ha un contatore di "infastidimento" per ogni giocatore che va da 0 (stato iniziale) a 3, il quale viene incrementato di 1 ad ogni colpo subito e decrementa ogni 10 secondi se non è ostile.
Quando il contatore sale a 3 diventa ostile verso il giocatore che lo ha provocato, e smette di esserlo una volta che il giocatore lo semina e il contatore scende a 2.
Se il giocatore è in creativa, la difficoltà del mondo è in pacifica o l'opzione ricercatore immortale è attiva questo sistema non funziona, e cambiano i dialoghi di quando viene colpito.

È ostile, nell'ordine, a:

-   I giocatori che lo hanno fatto arrabbiare
-   Il mob che lo ha attaccato per ultimo *(se l'impostazione che gli permette di interagire con i mob è attiva)*
-   I mob di certe categorie *(Zombie, scheletri e raider di ogni tipo + vex)* che lo stanno puntando
-   Mob delle categorie sopra ANCHE SE non lo stanno puntando che sono a meno di 10 blocchi di distanza da lui *(se una impostazione apposita è attiva)*

Quando è aggressivo rifiuterà scambi o targhette, e avrà dialoghi limitati.

Se è aggressivo e riceve una freccia entro un cono di 90 gradi di fronte a sé la para.

</details>

### Effetti

<details>
<summary>Effetti</summary>

Possiede i seguenti effetti unici:

-   Serenità: attivo quando non è aggressivo, prende 1 punto danno da qualsiasi fonte *(eccetto vuoto, comando /kill e giocatori in creativa)*;
-   Spirito combattivo: attivo quando è aggressivo, riceve il 35% di danno in meno da qualsiasi fonte *(per bilanciare i danni magici, applicato prima di ogni altro calcolo e bypassato dal danno da vuoto e dal comando /kill)*;
-   Giustizia: quando combatte contro i mob o sta venendo cheesato, rigenera un cuore al secondo *(esistono diversi livelli che funzionano come rigenerazione)*.

</details>

### Anti-cheese

<details>
<summary>Anti-cheese</summary>

Ci sono due sistemi anti exploit/cheat configurabili dalle impostazioni:

- Controlla quanto tempo è passato dall'ultima volta in cui è stato nei pressi della tenda, e se sono passati più di 5 minuti usa una ender pearl per tornare a casa; se l'opzione è attiva non può entrare nei portali del Nether o dell'End. La stessa opzione lo fa tornare alla tenda quando è bloccato da più di tre secondi dentro un muro.
- Mentre è aggressivo controlla se è bloccato o intrappolato, e se lo è beve una pozione del Maestro delle Tartarughe e attiva un regen passivo per non lasciarsi cheesare. La stessa opzione gli impedisce di prendere danno da soffocamento quando è sotto il 50% di vita.
    - Ha un contatore che viene incrementato quando valgono le seguenti condizioni: non si è allontanato di almeno 4 blocchi dall'ultima posizione registrata, è stato colpito negli ultimi 2 secondi, non attacca da almeno 5 secondi. Quando smette di valere una delle condizioni resetta la posizione registrata e il contatore.

</details>

## Oggetti

Nella mano destra ha il suo speciale **Pugnale del Ricercatore** con Ripristino e Indistruttibilità III, il quale ha 5 punti di attacco.

Se si trova in difficoltà usa i seguenti oggetti mentre rallenta, in ordine di priorità:

-   **Ender pearl** per tornare alla tenda, quando valgono le condizioni citate sopra
-   **Pozione di salto II**, quando il nemico è più in alto di almeno due blocchi rispetto a lui ed è a meno di 4 blocchi di distanza
-   **Pozione del Maestro delle Tartarughe II**, quando è bloccato da più da più di due secondi durante un combattimento (vedi dettagli sopra)
-   **Respirazione Subacquea**; quando riceve danno da annegamento
-   **Resistenza dal Fuoco**, quando riceve danno da fuoco o da lava
-   **Rigenerazione II**, quando non ha tutti gli hp
-   **Bottiglia di miele**, quando riceve danno da avvelenamento

## Drop

<details>
<summary>Drop</summary>

Se ucciso rilascia 25 punti esperienza (5 in più di un ravager, metà di un Wither) e droppa il pugnale non danneggiato a cui viene aggiunto l'incantesimo di Anatema V*.
Se l'opzione ricercatore singolo è attiva una volta ucciso sparirà dal mondo per sempre (o almeno finché non si userà il comando [`/greset`](https://github.com/filloax/ruins-of-growsseth/wiki/ITA-%E2%80%90-Comandi-mod#greset)).

*\*Come mai non lo ha anche quando lo possiede lui? Batteva 3 wither da solo, ecco perchè.*

</details>

## Attributi e parametri

<details>
<summary>Attributi e parametri</summary>

-   40 punti di salute massima (20 cuori)
-   10 punti di armatura e 0 punti di toughness
-   0,6 di velocità di movimento quando se ne va in giro e torna alla tenda (i villici normali hanno 0,5)
-   0,7 di velocità di movimento quando è aggressivo, che viene aumentata del 30% per 3 secondi ogni volta che riceve danno
-   20 blocchi di follow range (oltre il quale smette di inseguire i mob ostili)
-   13 punti di attacco di base (a cui si somma il danno del pugnale)
-   0.7 blocchi di attack range iniziale (per riferimento: altri mob hanno 0,828)

</details>
