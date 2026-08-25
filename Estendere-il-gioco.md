Il progetto è pensato per crescere **aggiungendo** classi, non modificando quelle esistenti
(principio Open/Closed). Ecco i punti di estensione principali.

## Aggiungere una nuova mappa
1. Scrivere un metodo che restituisce la "pianta" testuale del livello (una riga per carattere) e
   la trasforma in `Mappa` con l'analisi già presente in `FabbricaMappe`.
2. **Registrare** la mappa nel registro `id → costruttore` dentro `FabbricaMappe`.

Non serve toccare motore, disegnatore o persistenza. Per far iniziare la partita da un'altra mappa,
basta cambiare il valore restituito da `idMappaIniziale()`.

## Aggiungere un tipo di terreno
1. Aggiungere una costante a `TipoCasella`, indicando se è calpestabile.
2. Associarle un carattere nella legenda di `FabbricaMappe`.
3. Definirne il disegno in `DisegnatoreMondo`.

## Aggiungere un tipo di oggetto
1. Creare una classe che implementi `Oggetto` (oppure `Consumabile` se ha un effetto immediato).
2. Aggiungere il caso corrispondente in `MapperStatoGioco` (dominio ⇄ DTO) e, se necessario, un
   nuovo valore in `TipoOggetto`.

Grazie a `Inventario.diTipo(...)` l'interfaccia continua a funzionare senza modifiche (p.es. il
sottomenu "Oggetto" mostra automaticamente tutti i consumabili posseduti).

## Aggiungere un comportamento nemico
Implementare `ComportamentoNemico` (metodo `scegliMossa`) e passarne un'istanza al `Nemico` in fase
di costruzione. Il combattimento non cambia.

## Aggiungere un'azione di combattimento
Implementare `AzioneCombattimento` (metodo `esegui`) e collegarla a un pulsante nella
`SchermataCombattimento`. Il `Combattimento` espone già le operazioni necessarie (infliggi danno,
mettiti in difesa, tenta la fuga), quindi non va modificato.

## Cambiare la curva di progressione
Implementare `Progressione` (costo dei livelli e bonus) e usarla al posto di `ProgressioneStandard`
quando si creano le `Statistiche`. Nessun'altra classe è coinvolta.

## Cambiare o estendere la persistenza
Fornire una nuova implementazione di `ArchivioGioco` (per esempio su database o su cloud) e
iniettarla nel punto di composizione `App`. Il resto del codice, che dipende solo dall'interfaccia,
non cambia. Riutilizzando `MapperStatoGioco` si evita di riscrivere la traduzione dominio ⇄ dati.

## Aggiungere una nuova schermata
Implementare l'interfaccia `Schermata` (nodo radice, eventuali tasti, aggancio alla comparsa) e
mostrarla con `GestoreSchermate.mostra(...)`. Le altre schermate non devono conoscerla.

## Aggiungere una schermata con il suo controllore (MVC)
Seguendo l'organizzazione MVC, una nuova funzione dell'interfaccia si aggiunge in tre passi:
1. definire l'interfaccia `Vista...` con ciò che il controllore dovrà chiedere alla vista;
2. scrivere il `Controller...` che opera sul modello e invoca quei metodi (senza JavaFX);
3. scrivere la schermata che implementa `Schermata` e la nuova interfaccia `Vista...`, e mostrarla
   con `GestoreSchermate.mostra(...)`.

Nessuna classe esistente va modificata.

## In sintesi

| Estensione | Punto di intervento | Cosa NON si tocca |
|---|---|---|
| Nuova mappa | `FabbricaMappe` | motore, UI, persistenza |
| Nuovo terreno | `TipoCasella`, `FabbricaMappe`, `DisegnatoreMondo` | logica di gioco |
| Nuovo oggetto | `Oggetto`/`Consumabile`, `MapperStatoGioco` | combattimento, UI |
| Nuovo comportamento nemico | `ComportamentoNemico` | combattimento |
| Nuova azione di combattimento | `AzioneCombattimento`, `SchermataCombattimento` | motore di combattimento |
| Nuova progressione | `Progressione` | tutto il resto |
| Nuova persistenza | `ArchivioGioco` (+ `App`) | dominio e UI |
| Nuova schermata | `Schermata` + `Vista...` + `Controller...` | le altre schermate, il modello |
