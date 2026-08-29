
Documentazione del progetto RPG per il corso di **MODELLAZIONE E GESTIONE DELLA CONOSCENZA** (Unicam,
A.A. 2025/26), matricola **125946**.

Questa Wiki descrive il gioco e, soprattutto, **come è fatto dentro**: quali responsabilità sono
state individuate, come sono distribuite fra classi e package, come vengono organizzati e salvati i
dati e in che modo il progetto è predisposto per essere ampliato.

## Indice

1. [Funzionalita implementate](Funzionalita)
2. [Architettura e responsabilità](Architettura-e-responsabilita)
3. [Classi e interfacce](Classi-e-interfacce)
4. [Organizzazione dei dati e persistenza](Organizzazione-dei-dati)
5. [Estendere il gioco](Estendere-il-gioco)

## Idea architetturale in una frase

Tutta la logica di gioco vive nel package `core`, **completamente indipendente da JavaFX**; lo strato
`ui` è l'unico a conoscere JavaFX e si limita a mostrare lo stato e a inoltrare i comandi al motore.
Questa separazione è la scelta di progettazione centrale: rende la stessa logica riutilizzabile in
futuro su piattaforme diverse (desktop, mobile, web) semplicemente sostituendo l'interfaccia.

Lo strato di interfaccia è a sua volta organizzato secondo il pattern **MVC**: il `core` è il
*Model*, le schermate sono le *View* e le classi in `ui/controller` sono i *Controller*.
Il dettaglio è nella pagina [Architettura e responsabilità](Architettura-e-responsabilita).

