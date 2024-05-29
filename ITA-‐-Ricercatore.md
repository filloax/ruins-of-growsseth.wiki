Qui ci va tutto ciò che riguarda il ricercatore ma non la sua quest, quindi il suo comportamento, come funziona ecc.

Parametri vari del Ricercatore:

- Di giorno se ne va in giro allontanandosi fino a 15 blocchi dal punto di spawn, come arriva la notte il raggio si riduce a 3 blocchi e torna dentro la tenda;
- 0,6 di velocità di movimento quando se ne va in giro e torna alla tenda (i villici normali hanno 0,5);
- 0,7 di velocità di movimento quando è aggressivo, che viene aumentata del 30% per 3 secondi ogni volta che riceve danno (così è veloce durante i combattimenti, ma lo si può seminare se si scappa via);
- 40 punti di salute massima (20 cuori);
- 10 punti di armatura (mezza barra) e 0 punti di toughness;
- 20 blocchi di follow range (dopo quanto smette di inseguire un mob contro cui è ostile);
- 13 punti di attacco di base (a cui si somma il danno del pugnale);
- Nella mano destra ha il suo pugnale con Ripristino e Indistruttibilità III, il quale ha 5 punti di attacco da sommare a quelli sopra;
- 0.7 blocchi di attack range iniziale (prima del calcolo del bounding box aggiunto nella 1.20.4) contro gli 0,828 di tutti gli altri mob, in modo che non colpisca da troppo lontano.

Ha un contatore di "infastidimento" per ogni giocatore che va da 0 (stato iniziale) a 3, il quale viene incrementato di 1 ad ogni colpo subito e decrementa ogni 10 secondi se non è ostile.
Quando il contatore sale a 3 diventa ostile verso il giocatore che lo ha provocato, e smette di esserlo una volta che il giocatore lo semina e il contatore scende a 2.
Se il giocatore è in creativa, la difficoltà del mondo è in pacifica o l'opzione ricercatore immortale è attiva questo sistema non funziona, e cambiano i dialoghi di quando viene colpito.

Ci sono due sistemi anti exploit/cheat configurabili dalle impostazioni:
- Controlla quanto tempo è passato dall'ultima volta in cui è stato nei pressi della tenda, e se sono passati più di 5 minuti usa una ender pearl per tornare a casa; se l'opzione è attiva non può entrare nei portali del Nether o dell'End.
- Mentre è aggressivo controlla se è bloccato o intrappolato, e se lo è beve una pozione del Maestro delle Tartarughe e attiva un regen passivo per non lasciarsi cheesare.<details><summary>Dettagli</summary>Ha un contatore che viene incrementato quando valgono le seguenti condizioni: non si è allontanato di almeno 4 blocchi dall'ultima posizione registrata, è stato colpito negli ultimi 2 secondi, non attacca da almeno 5 secondi. Quando smette di valere una delle condizioni resetta la posizione registrata e il contatore.</details>

Se si trova in difficoltà usa i seguenti oggetti mentre rallenta di 0,1 unità di movimento, in ordine di priorità:

- Ender pearl per tornare alla tenda, quando valgono le condizioni citate sopra;
- Pozione di salto II, quando il nemico è più in alto di almeno due blocchi rispetto a lui ed è a meno di 4 blocchi di distanza;
- Pozione del Maestro delle Tartarughe II, quando è bloccato da più da più di due secondi durante un combattimento (vedi dettagli sopra);
- Respirazione Subacquea; quando riceve danno da annegamento;
- Resistenza dal Fuoco, quando riceve danno da fuoco o da lava;
- Rigenerazione II, quando non ha tutti gli hp;
- Bottiglia di miele, quando riceve danno da avvelenamento.

È ostile, nell'ordine, a:
- I giocatori che lo hanno fatto arrabbiare;
- Il mob che lo ha attaccato per ultimo (se l'impostazione che gli permette di interagire con i mob è attiva);
- I mob di certe categorie (Zombie, scheletri e raider di ogni tipo + vex) che lo stanno puntando;
- Mob delle categorie sopra ANCHE SE non lo stanno puntando che sono a meno di 10 blocchi di distanza da lui (se una impostazione apposita è attiva);

Quando è aggressivo rifiuta di fare scambi o prendere nome da targhetta, e non fa nessun dialogo tranne i seguenti:
- Dialoghi del venire colpito da un giocatore con cui non ce l'ha ancora;
- Dialogo di attivazione dell'anticheat;
- Dialogo che fa quando scende sotto un terzo di vita;
- Dialogo di morte.

Possiede i seguenti effetti unici (ottenibili altrimenti solo tramite comando):
- Serenità: attivo quando non è aggressivo, prende 1 punto danno da qualsiasi fonte (eccetto vuoto, comando /kill e giocatori in creativa);
- Spirito combattivo: attivo quando è aggressivo, riceve il 35% di danno in meno da qualsiasi fonte (applicato prima di ogni altro calcolo e bypassato dal danno da vuoto e dal comando /kill, serve per bilanciare i danni magici);
- Giustizia: quando combatte contro i mob o sta venendo cheesato, rigenera un cuore al secondo (esistono diversi livelli che funzionano come rigenerazione).

Se è aggressivo e riceve una freccia entro un cono di 90 gradi di fronte a sé la para.

<details>
<summary>Spoiler in caso lo si uccida</summary>

Se ucciso rilascia 25 punti esperienza (5 in più di un ravager, metà di un Wither) e droppa il pugnale non danneggiato a cui viene aggiunto l'incantesimo di Anatema V (non lo ha di base perché altrimenti batterebbe tre Wither da solo, ma di lore dovrebbe averlo).
Se l'opzione ricercatore singolo è attiva una volta ucciso sparirà dal mondo per sempre (o almeno finché non si userà il comando /greset e se ne spawnerà uno nuovo).
</details>
