Elenco delle classi e interfacce con la loro responsabilità. Il package radice è
`it.unicam.cs.mpgc.rpg125946`.

## `core.model.geometry`
| Tipo | Responsabilità |
|---|---|
| `Posizione` | Coordinata immutabile di griglia; produce nuove posizioni traslate. |
| `Direzione` | Le quattro direzioni cardinali con il proprio spostamento unitario. |

## `core.model.stats`
| Tipo | Responsabilità |
|---|---|
| `Statistiche` | Custodisce PV, PM, attacco, difesa, livello, esperienza, oro e li fa evolvere in modo coerente; notifica gli osservatori. |
| `Progressione` *(interfaccia)* | Strategia: costo in esperienza dei livelli e bonus di promozione. |
| `ProgressioneStandard` | Progressione di riferimento (soglia lineare, bonus fissi). |
| `BonusLivello` *(record)* | Incrementi di statistiche concessi salendo di livello. |
| `OsservatoreStatistiche` *(interfaccia)* | Observer: riceve le notifiche di cambiamento/salita di livello. |

## `core.model.item`
| Tipo | Responsabilità |
|---|---|
| `Oggetto` *(interfaccia)* | Astrazione minima di un oggetto trasportabile. |
| `Consumabile` *(interfaccia)* | Oggetto con effetto immediato applicabile alle statistiche. |
| `Arma` | Oggetto equipaggiabile con bonus all'attacco. |
| `Pozione` | Consumabile che ripristina PV. |
| `TipoOggetto` *(enum)* | Categoria dell'oggetto (discriminatore per la persistenza). |
| `Inventario` | Contenitore ordinato di oggetti, con filtro per tipo. |

## `core.model.entity`
| Tipo | Responsabilità |
|---|---|
| `Entita` *(interfaccia)* | Elemento con identità e posizione sulla mappa. |
| `Personaggio` *(astratta)* | Base per chi combatte: statistiche, inventario, potenze effettive. |
| `Giocatore` | Personaggio dell'utente; può equipaggiare un'arma. |
| `Nemico` | Avversario con comportamento e ricompense. |
| `Png` | Personaggio non giocante con battute di dialogo. |

## `core.world`
| Tipo | Responsabilità |
|---|---|
| `TipoCasella` *(enum)* | Tipi di terreno e loro calpestabilità. |
| `Mappa` | Griglia di terreni più le entità presenti; distingue terreno ed entità. |
| `FabbricaMappe` | Costruisce le mappe da una "pianta" testuale; registro delle mappe disponibili. |

## `core.combat` e `core.combat.behavior`
| Tipo | Responsabilità |
|---|---|
| `Combattimento` | Governa un duello a turni e applica le regole di danno. |
| `AzioneCombattimento` *(interfaccia)* | Command: una mossa del giocatore. |
| `AzioneAttacco` / `AzioneDifesa` / `AzioneUsaOggetto` / `AzioneFuga` | Le quattro mosse concrete. |
| `EsitoTurno` *(record)* | Messaggi ed esito di un round. |
| `EsitoCombattimento` *(enum)* | Stato del duello: in corso, vittoria, sconfitta, fuga. |
| `ComportamentoNemico` *(interfaccia)* | Strategy: come agisce un nemico. |
| `ComportamentoAggressivo` / `ComportamentoPrudente` | Due strategie concrete. |
| `MossaNemico` *(enum)* | Attacca o difendi. |

## `core.engine`
| Tipo | Responsabilità |
|---|---|
| `MotoreGioco` | Interpreta i movimenti, riconosce incontri/dialoghi, applica le vittorie; crea nuove partite. |
| `StatoGioco` | Fotografia salvabile della partita (giocatore, mappa, nemici sconfitti). |
| `EsitoMovimento` *(record)* | Esito di un tentativo di movimento (spostato/bloccato/incontro/dialogo). |
| `RicompensaVittoria` *(record)* | Riepilogo delle ricompense dopo una vittoria. |

## `core.persistence`, `core.persistence.dto`, `core.persistence.json`
| Tipo | Responsabilità |
|---|---|
| `ArchivioGioco` *(interfaccia)* | Repository: salva/carica/verifica/elimina la partita. |
| `ArchivioGiocoJson` | Implementazione su file JSON (usa Gson); si occupa solo dell'I/O. |
| `MapperStatoGioco` | Traduce lo stato di gioco nei DTO e viceversa. |
| `EccezionePersistenza` | Errore di dominio per problemi di salvataggio/caricamento. |
| `DatiSalvataggio`, `DatiGiocatore`, `DatiStatistiche`, `DatiOggetto`, `DatiPosizione` | DTO: forma "piatta" e serializzabile dei dati. |

## `ui.controller` — il ruolo *Controller* di MVC
| Tipo | Responsabilità |
|---|---|
| `ControllerMenu` | Gestisce nuova partita e ripresa del salvataggio; interroga l'archivio. |
| `ControllerMondo` | Traduce i comandi di movimento in operazioni sul motore e decide cosa mostrare; gestisce salvataggio e uscita. |
| `ControllerCombattimento` | Costruisce i comandi di combattimento, li fa eseguire, applica la vittoria e indirizza al termine del duello. |
| `VistaMenu` *(interfaccia)* | Ciò che il controllore del menu chiede alla vista. |
| `VistaMondo` *(interfaccia)* | Ciò che il controllore dell'esplorazione chiede alla vista. |
| `VistaCombattimento` *(interfaccia)* | Ciò che il controllore del combattimento chiede alla vista. |

> Nessuna di queste classi importa JavaFX: è ciò che consente di collaudarle senza interfaccia
> grafica e di riusarle con una vista diversa.

## `ui`, `ui.hud`, `ui.render`, `ui.screen` — il ruolo *View* di MVC
| Tipo | Responsabilità |
|---|---|
| `Avvio` | Punto di ingresso; avvia JavaFX evitando l'errore dei componenti mancanti. |
| `App` | Punto di composizione: crea le dipendenze concrete e mostra il menu. |
| `Schermata` *(interfaccia)* | Astrazione di una schermata (radice, tasti, comparsa). |
| `GestoreSchermate` | Coordina il passaggio da una schermata all'altra su un'unica scena. |
| `PannelloStatistiche` | HUD delle statistiche; osservatore delle `Statistiche`. |
| `DisegnatoreMondo` | Disegna mappa, entità e giocatore su `Canvas` (solo forme, nessuna immagine). |
| `SchermataMenu` | Vista del menu iniziale; implementa `VistaMenu` e delega a `ControllerMenu`. |
| `SchermataMondo` | Vista dell'esplorazione; implementa `VistaMondo`, traduce i tasti in intenzioni per `ControllerMondo`. |
| `SchermataCombattimento` | Vista del combattimento; implementa `VistaCombattimento` e delega a `ControllerCombattimento`. |
| `SchermataFineGioco` | Schermata di sconfitta. |
