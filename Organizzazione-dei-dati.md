## Cosa viene salvato

L'unità di salvataggio è `StatoGioco`, che raccoglie **tutto** ciò che serve per riprendere la
partita:

- la **mappa corrente** (solo il suo identificatore);
- lo **stato completo del giocatore** (nome, posizione, statistiche, inventario, arma equipaggiata);
- l'insieme degli **identificatori dei nemici già sconfitti**.

Tenere lo stato nel `core` (e non nell'interfaccia) è ciò che rende la persistenza semplice e
indipendente dalla grafica.

## Dominio, DTO e Mapper

Il modello di dominio è ricco di comportamento e non è adatto a essere serializzato direttamente.
Si usano quindi dei **DTO** (*Data Transfer Object*), classi di soli dati con campi pubblici:

- `DatiSalvataggio` → identificatore della mappa, `DatiGiocatore`, lista di id sconfitti;
- `DatiGiocatore` → nome, `DatiPosizione`, `DatiStatistiche`, lista di `DatiOggetto`, nome dell'arma
  equipaggiata;
- `DatiStatistiche` → tutti i valori numerici del personaggio;
- `DatiOggetto` → `tipo` (per ricostruire la sottoclasse), `nome`, `descrizione`, `valore` (bonus
  d'attacco per le armi, cura per le pozioni);
- `DatiPosizione` → coordinate `x`, `y`.

La classe `MapperStatoGioco` traduce **dominio → DTO** (in salvataggio) e **DTO → dominio** (in
caricamento). Separare la traduzione dai DTO mantiene questi ultimi "puri" e l'archivio concentrato
sull'I/O.

### Perché la mappa non viene serializzata per intero

In fase di caricamento il mapper **rigenera** la mappa dal suo identificatore tramite `FabbricaMappe`
e poi **rimuove** i nemici il cui id compare fra quelli sconfitti. Così non è necessario salvare
l'intera griglia: si memorizza solo l'identificatore della mappa più la lista dei nemici già
battuti. È una scelta efficiente e robusta rispetto a modifiche future del layout.

## Formato su disco

Il salvataggio è un file **JSON** leggibile, prodotto e riletto con la libreria **Gson**. Il percorso
predefinito è `~/.rpg125946/salvataggio.json` (cartella personale dell'utente).

Esempio di file di salvataggio a inizio partita:

```json
{
  "idMappa": "villaggio",
  "giocatore": {
    "nome": "Eroe",
    "posizione": { "x": 7, "y": 6 },
    "statistiche": {
      "livello": 1, "esperienza": 0, "oro": 20,
      "pvMassimi": 50, "pv": 50, "pmMassimi": 50, "pm": 50,
      "attacco": 10, "difesa": 5
    },
    "inventario": [
      { "tipo": "ARMA",    "nome": "Spada corta", "descrizione": "Una lama affidabile.", "valore": 3 },
      { "tipo": "POZIONE", "nome": "Pozione",     "descrizione": "Ripristina 25 PV.",    "valore": 25 },
      { "tipo": "POZIONE", "nome": "Pozione",     "descrizione": "Ripristina 25 PV.",    "valore": 25 }
    ],
    "nomeArmaEquipaggiata": "Spada corta"
  },
  "idNemiciSconfitti": []
}
```

## L'astrazione della persistenza

Il resto dell'applicazione non conosce Gson né i file: dipende dall'interfaccia `ArchivioGioco`, con
i metodi `salva`, `carica`, `esisteSalvataggio` ed `elimina`. L'implementazione concreta
`ArchivioGiocoJson` riceve dal costruttore il percorso del file e la `FabbricaMappe`, senza "cablare"
dipendenze: è quindi facile da testare (basta un percorso temporaneo) e sostituibile con un'altra
tecnologia (vedi [Estendere il gioco](Estendere-il-gioco)). Gli errori tecnici vengono incapsulati in
`EccezionePersistenza`, così gli strati superiori non devono conoscerne i dettagli.