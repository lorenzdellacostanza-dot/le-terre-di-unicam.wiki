## Obiettivo di progettazione

La specifica richiede che la logica di gioco **non dipenda** dalla tecnologia grafica, così da poter
essere riutilizzata su desktop, mobile o web. Il progetto è quindi diviso in due mondi:

- **`core`** — modello, regole, motore e persistenza. Non contiene un solo `import` di JavaFX.
- **`ui`** — l'interfaccia JavaFX, unico strato che conosce la grafica.

La dipendenza va **in una sola direzione**: `ui` → `core`. Il `core` ignora del tutto l'esistenza
dell'interfaccia.

## Organizzazione a livelli e dipendenze fra package

```
        ui  ──────────────► core.engine ──► core.world ──► core.model
        │                        │              │              ▲
        │                        ▼              ▼              │
        └──────────────► core.persistence ──► core.combat ─────┘
```

- `core.model` (geometria, statistiche, oggetti, entità) è la base e non dipende da nessun altro
  package del progetto.
- `core.world` e `core.combat` costruiscono sul modello.
- `core.engine` coordina esplorazione e stato di gioco.
- `core.persistence` traduce lo stato in dati salvabili e viceversa.
- `ui` sta sopra a tutto e dipende solo da astrazioni pubbliche del `core`.

## Il pattern MVC (Model-View-Controller)

L'interfaccia è organizzata secondo MVC, con i tre ruoli assegnati esplicitamente a classi diverse.

| Ruolo | Chi lo interpreta | Compito |
|---|---|---|
| **Model** | tutto il package `core` | Dati e regole del gioco. Non conosce né la vista né il controllore. |
| **View** | `SchermataMenu`, `SchermataMondo`, `SchermataCombattimento` (+ `DisegnatoreMondo`, `PannelloStatistiche`) | Disegna, mostra messaggi e raccoglie i gesti dell'utente. Nessuna regola di gioco. |
| **Controller** | `ControllerMenu`, `ControllerMondo`, `ControllerCombattimento` | Riceve le intenzioni dell'utente, opera sul modello e decide cosa la vista deve mostrare. |

### Come comunicano

```
   utente ──gesto──► View ──intenzione──► Controller ──comando──► Model
                       ▲                      │                     │
                       └──── richieste ───────┘                     │
                       ▲                                            │
                       └──────── notifiche (Observer) ──────────────┘
```

1. L'utente preme un tasto o un pulsante: la **View** non lo interpreta, lo gira al **Controller**
   (`controller.muovi(Direzione.DESTRA)`, `controller.attacca()`).
2. Il **Controller** chiede al **Model** di fare il lavoro (`motore.muovi(...)`,
   `combattimento.eseguiTurno(...)`) e ne riceve un esito.
3. In base all'esito, il Controller chiede alla View di mostrare qualcosa
   (`vista.ridisegnaMondo()`, `vista.mostraDialogo(png)`, `vista.mostraProseguimento("Continua")`).
4. In parallelo, il Model notifica da sé i cambiamenti di statistiche tramite
   `OsservatoreStatistiche`: è così che le barre di PV/PM si aggiornano senza che nessuno le tocchi
   a mano. Questa notifica diretta Model → View è parte integrante di MVC.

### Il dettaglio che rende il pattern "vero"

I controllori **non contengono una sola riga di JavaFX**. Per parlare con la vista non usano la
classe concreta della schermata, ma un'interfaccia che dichiara solo ciò di cui hanno bisogno:
`VistaMenu`, `VistaMondo`, `VistaCombattimento`. Le schermate le implementano.

Questo produce due vantaggi concreti:

- **collaudabilità**: si può verificare un controllore con una vista finta, senza avviare la
  finestra;
- **sostituibilità**: la stessa logica di coordinamento potrebbe pilotare un'interfaccia diversa
  (da terminale, mobile, web) fornendo un'altra implementazione delle interfacce `Vista*`.

È lo stesso principio di inversione delle dipendenze già usato per `ArchivioGioco`, applicato al
confine fra controllore e vista.

## Responsabilità individuate (e dove vivono)

| Responsabilità | Dove |
|---|---|
| Rappresentare una posizione sulla griglia | `Posizione` |
| Custodire e far evolvere le statistiche | `Statistiche` |
| Decidere costo dei livelli e bonus | `Progressione` (strategia) |
| Notificare i cambiamenti di stato alla vista | `OsservatoreStatistiche` (observer) |
| Modellare oggetti, armi, pozioni, inventario | package `core.model.item` |
| Rappresentare le entità (giocatore, nemico, PNG) | package `core.model.entity` |
| Descrivere la mappa e costruirla | `Mappa`, `FabbricaMappe` |
| Decidere la mossa di un nemico | `ComportamentoNemico` (strategia) |
| Governare un combattimento a turni | `Combattimento` |
| Rappresentare una mossa del giocatore | `AzioneCombattimento` (command) |
| Interpretare i comandi di movimento e le interazioni | `MotoreGioco` |
| Contenere lo stato salvabile della partita | `StatoGioco` |
| Salvare/caricare la partita | `ArchivioGioco` (repository) + `ArchivioGiocoJson` |
| Tradurre dominio ⇄ dati | `MapperStatoGioco` + DTO |
| Coordinare input, modello e vista (Controller MVC) | `ControllerMenu`, `ControllerMondo`, `ControllerCombattimento` |
| Contratto fra controllore e vista | `VistaMenu`, `VistaMondo`, `VistaCombattimento` |
| Mostrare e coordinare le schermate | package `ui` |
| Disegnare il mondo | `DisegnatoreMondo` |

## Principi SOLID applicati

- **Single Responsibility** — ogni classe ha un compito solo: p.es. `Statistiche` custodisce i
  numeri, `Combattimento` applica le regole di danno, `ArchivioGiocoJson` fa solo I/O.
- **Open/Closed** — si aggiungono mappe, oggetti, comportamenti, azioni e schermate creando **nuove**
  classi, senza modificare quelle esistenti (vedi [Estendere il gioco](Estendere-il-gioco)).
- **Liskov** — `Mappa` e `DisegnatoreMondo` lavorano su `Entita` e trattano in modo uniforme
  `Giocatore`, `Nemico` e `Png`.
- **Interface Segregation** — le astrazioni sono piccole: un `Consumabile` non trascina metodi
  d'attacco; il `Png`, che non combatte, implementa `Entita` e non `Personaggio`.
- **Dependency Inversion** — `ui` e la logica dipendono da interfacce (`ArchivioGioco`,
  `Progressione`, `ComportamentoNemico`, `Schermata`), non da implementazioni concrete. Le
  implementazioni vengono create e "iniettate" nel punto di composizione (`App`).

## Pattern di progetto utilizzati

- **Strategy**: `Progressione`, `ComportamentoNemico`.
- **Command**: `AzioneCombattimento` e le sue implementazioni.
- **Observer**: `OsservatoreStatistiche` (l'HUD osserva le statistiche).
- **Repository**: `ArchivioGioco`.
- **Factory**: `FabbricaMappe`.
- **MVC (Model-View-Controller)**: organizzazione dell'intero strato di interfaccia.
- **DTO + Mapper**: package `core.persistence` (separazione fra dominio e formato dei dati)
