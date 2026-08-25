## Esplorazione
- Mondo a griglia visto dall'alto, con **telecamera** che segue il giocatore e resta agganciata ai
  bordi della mappa.
- Movimento nelle quattro direzioni con **collisioni**: sono bloccati sia i terreni non calpestabili
  (acqua, alberi, case, staccionate) sia le celle occupate da un'entità.
- **Dialoghi** con un personaggio non giocante (PNG), a battute successive.

## Combattimento a turni
- Si avvia entrando in contatto con un nemico.
- Quattro azioni per il giocatore: **Attacca**, **Difendi**, **Usa oggetto**, **Fuggi**.
- **Comportamenti nemici** differenziati: lo slime è sempre aggressivo, il goblin è prudente e si
  difende quando è in difficoltà.
- Calcolo del danno con piccola **varianza casuale** e riduzione se ci si difende.
- Al termine: assegnazione di **esperienza, oro ed eventuale bottino**, con possibile **salita di
  livello** immediata.

## Personaggio e progressione
- Statistiche: **PV, PM, attacco, difesa, livello, esperienza, oro**.
- **Inventario** con armi equipaggiabili (bonus all'attacco) e pozioni curative.
- **Progressione** a livelli: soglie di esperienza crescenti e bonus alle statistiche ad ogni
  promozione, con ripristino di PV/PM.

## Interfaccia
- **HUD** con nome dell'eroe, barre di PV (rosso), PM (blu) ed esperienza (giallo) e valori numerici,
  aggiornato automaticamente quando le statistiche cambiano.
- **Menu iniziale**: scelta del nome dell'eroe, *Nuova partita*, *Continua* (attivo solo se esiste un
  salvataggio) ed *Esci*.
- **Schermata di sconfitta** quando i PV arrivano a zero.

## Persistenza
- **Salvataggio e caricamento** della partita su file **JSON**, dalla schermata di esplorazione.
- Il salvataggio conserva mappa corrente, stato completo del giocatore e nemici già sconfitti.
