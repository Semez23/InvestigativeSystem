# Project Plan: InvestigativeSystem

- **Nome del Progetto:** InvestigativeSystem
- **Corso:** Ingegneria del Software - A.A. 2026/2027
- **Docenti:** Prof. Angelo Gargantini, Dott.ssa Silvia Bonfanti
- **Repository GitHub:** `https://github.com/Semez23/InvestigativeSystem`

---

### Tabella delle Versioni del Documento

| Versione | Data | Autori | Note / Modifiche |
| :--- | :--- | :--- | :--- |
| **0.1.0** | 1/12/2026 | Filippo Mecca | Stesura iniziale completa del documento (sezioni) e assegnazione dei ruoli |
| **0.2.0** | 1/12/2026 | Filippo Mecca | Definizione del modello. Modificato da "modello ispirato ad Agile/Scrum" a "processo Iterativo-Incrementale" |
| **0.3.0** | 11/12/2026 | Filippo Mecca | Struttura organizzativa del Team ispirata alla "Squadra Agile" |
| **0.4.0** | 11/12/2026 | Filippo Mecca | Stesura delle linee guide e procedure da eseguire |
| **0.5.0** | 15/12/2026 | Filippo Mecca | Definizione delle attività di gestione |
| **0.6.0** | 15/12/2026 | Filippo Mecca | Definizione dei Rischi e misure di contenimento |
| **0.7.0** | 15/12/2026 | Filippo Mecca | Staffing |
| **0.8.0** | 15/12/2026 | Filippo Mecca | Definizione metodi e tecniche |
| **0.9.0** | 15/12/2026 | Filippo Mecca | Garanzia della qualità del progetto |
| **0.10.0** | 15/12/2026 | Filippo Mecca | Definizione delle risorse | 
| **0.11.0** | 29/12/2026 | Filippo Mecca | Definizione delle tempistiche | 
| **0.12.0** | 29/12/2026 | Filippo Mecca | Gestione delle modifiche |
| **0.13.0** | 29/12/2026 | Filippo Mecca | Modalità di consegna |




---

## 1. Introduction (Introduzione)

- **Scopo del documento:** Il presente Project Plan definisce l'organizzazione del team, la pianificazione temporale, le metodologie di sviluppo, la gestione dei rischi e le risorse necessarie per la realizzazione della piattaforma software *InvestigativeSystem*.
- **Obiettivi del sistema:** Realizzare un'applicazione desktop in Java pensata per un reparto investigativo che gestisce casi di omicidio e indagini complesse. Il sistema consentirà agli operatori di:
  - Gestire l'anagrafica e lo stato dei **Casi investigativi** (es. *Aperto*, *In Corso*, *Sospeso*, *Chiuso/Archiviato*).
  - Tracciare le **Persone coinvolte** nel caso, distinguendo i rispettivi ruoli (sospettati, ricercati, testimoni, vittime, investigatori).
  - Archiviare e monitorare **Prove e Reperti** fisici o digitali, mantenendo traccia della relativa catena di custodia.
  - Registrare i risultati delle **Analisi della Scientifica** (impronte digitali, profili DNA, analisi balistiche, referti tossicologici) associati ai reperti.
  - Formulare e collegare diverse **Ipotesi e ricostruzioni investigative** collegate agli indizi.
  - Creare **collegamenti trasversali** tra casi simili (es. modus operandi condiviso), persone e prove.
- **Ambito (Scope):** L'applicazione include la logica di dominio completa, la persistenza locale tramite database embedded e un'interfaccia grafica desktop realizzata in **JavaFX (FXML)** secondo il pattern architetturale Model-View-Controller (MVC). Non sono previsti collegamenti a banche dati esterne in rete o sistemi governativi reali.

---

## 2. Process Model (Modello di Processo)

### Modello adottato e motivazione

Per lo sviluppo di *InvestigativeSystem* si adotta un **modello iterativo-incrementale**, preceduto da una fase di pianificazione e progettazione generale.

La scelta è motivata dalle dimensioni contenute del team, dalla possibilità di suddividere il sistema in incrementi funzionali e dalla necessità di individuare tempestivamente eventuali problematiche progettuali e implementative.

Tale approccio consente di ottenere versioni progressivamente più complete del software, verificando i risultati intermedi e adattando lo sviluppo alle eventuali modifiche dei requisiti.

### Articolazione del processo

- **Fase preliminare:** stesura e approvazione del Project Plan, analisi generale dei requisiti, modellazione UML preliminare, definizione dell'architettura e configurazione dell'ambiente di sviluppo.
- **Incremento 1:** gestione dei casi investigativi e delle persone coinvolte.
- **Incremento 2:** gestione dei reperti, della catena di custodia e delle analisi scientifiche.
- **Incremento 3:** gestione delle ipotesi investigative e dei collegamenti trasversali.
- **Fase conclusiva:** testing complessivo, analisi della qualità del codice, eventuale refactoring, revisione della documentazione e preparazione della consegna.

Ogni incremento comprende l'analisi di dettaglio dei requisiti, la progettazione, l'implementazione della logica applicativa, della persistenza e dell'interfaccia grafica, il testing e l'aggiornamento della documentazione.

All'inizio di ogni incremento il team concorda gli obiettivi e distribuisce le attività attraverso GitHub Issues. Al termine vengono verificati i risultati, revisionati gli artefatti e pianificate le attività successive.

### Milestones

| ID | Pietra miliare | Criterio di verifica |
|---|---|---|
| M1 | Completamento della fase preliminare | Project Plan approvato e progettazione generale revisionata. |
| M2 | Completamento dell'incremento 1 | Gestione dei casi e delle persone funzionante e testata. |
| M3 | Completamento dell'incremento 2 | Gestione dei reperti e delle analisi integrata e testata. |
| M4 | Completamento dell'incremento 3 | Tutte le funzionalità previste implementate, integrate e testate. |
| M5 | Completamento del progetto | Verifica finale del software e della documentazione richiesta. |

### Percorso critico

Le principali dipendenze individuate riguardano il completamento della progettazione generale, la realizzazione degli incrementi funzionali e le verifiche conclusive.

Il percorso critico sarà determinato sulla base delle dipendenze e delle durate delle attività, definite nella sezione relativa alla pianificazione temporale.

---

## 3. Organization of the Project (Organizzazione del progetto)

### Struttura organizzativa

Il team è composto da quattro membri e adotta una struttura organizzativa ispirata alla **Squadra Agile**, coerentemente con il modello di sviluppo iterativo-incrementale scelto.

L'organizzazione è caratterizzata da collaborazione, comunicazione diretta tra i membri, autodisciplina e assenza di una gerarchia rigida.

Tutti i membri partecipano alle attività di analisi dei requisiti, modellazione UML, implementazione, testing e revisione del codice.

### Ruoli e responsabilità

In considerazione delle dimensioni del team, ciascun membro ricopre più ruoli, al fine di velocizzare le tempistiche di progetto. 

| Membro | Ruolo | Responsabilità |
|---|---|---|
| Filippo Mecca| Project Manager e sviluppatore | Coordinamento del progetto, monitoraggio delle scadenze, gestione delle attività e sviluppo della logica dei casi investigativi. |
| Simone Bertocchi | Sviluppatore | Gestione dei reperti, della catena di custodia, delle analisi scientifiche e delle ipotesi investigative. |
| Fabio Pezzoli | Progettista, sviluppatore e tester | Modellazione delle classi, architettura, persistenza dei dati e coordinamento del testing e della qualità. |
| Ali Ammerti | Progettista e sviluppatore | Progettazione dell'interfaccia grafica, configurazione del progetto e integrazione dei componenti applicativi. |

Le responsabilità principali rimangono invariate durante gli incrementi, garantendo continuità nello sviluppo dei componenti assegnati. I membri collaborano e si supportano reciprocamente.

Il Project Manager partecipa allo sviluppo e svolge una funzione di coordinamento. Le decisioni progettuali vengono condivise all'interno del team.

La verifica degli artefatti e del codice avviene mediante revisione reciproca, garantendo, per quanto possibile, la separazione tra sviluppo e verifica.

### Coordinamento e comunicazione

Il team si riunisce indicativamente una volta alla settimana per pianificare le attività, verificare lo stato di avanzamento e affrontare eventuali problematiche.

La comunicazione avviene attraverso WhatsApp, Microsoft Teams e incontri in presenza. GitHub viene utilizzato per la gestione delle attività, la condivisione degli artefatti e la tracciabilità dei contributi individuali.

### Rapporti con organizzazioni e utenti

Il progetto è sviluppato nell'ambito dell'insegnamento di Ingegneria del Software dell'Università degli Studi di Bergamo.

Il contesto investigativo viene simulato mediante scenari fittizi e informazioni ricavate da fonti pubbliche. Le esigenze degli utilizzatori vengono individuate durante l'analisi dei requisiti e riesaminate al termine di ciascun incremento.

### Formazione

Il team prevede attività di approfondimento delle metodologie, delle tecnologie e degli strumenti adottati attraverso il materiale didattico, la documentazione tecnica e la condivisione delle conoscenze tra i membri.

## 4. Standards, Guidelines, Procedures (Standard, linee guida e procedure)

### Standard di programmazione e modellazione

Per lo sviluppo del software si adottano le convenzioni di programmazione Java definite da Oracle, con particolare attenzione alla denominazione delle classi, dei metodi e delle variabili, alla leggibilità del codice e all'utilizzo di commenti Javadoc per le classi e i metodi principali.

Per la modellazione del sistema si adotta la notazione UML, garantendo la coerenza tra requisiti, diagrammi e implementazione.

Il codice non deve contenere riferimenti assoluti a percorsi locali, al fine di garantire la portabilità del progetto.

### Procedure di collaborazione e gestione della configurazione

Il team utilizza un repository GitHub condiviso con i docenti (`garganti` e `silviabonfanti`).

Si adottano le seguenti procedure:

- Utilizzo di GitHub Issues per la definizione e l'assegnazione delle attività.
- Creazione di branch dedicati alle funzionalità e alle modifiche della documentazione.
- Utilizzo di messaggi di commit sintetici e descrittivi delle modifiche apportate.
- Integrazione delle modifiche nel branch principale (`main`) mediante Pull Request, previa revisione da parte di almeno un altro membro del team.
- Configurazione del file `.gitignore` per escludere i file generati dalla compilazione, mantenendo nel repository i file necessari alla configurazione del progetto, inclusi `.project` e `.classpath`.

### Gestione della documentazione

La documentazione viene prodotta progressivamente in formato Markdown e versionata mediante GitHub.

I documenti e i diagrammi UML vengono aggiornati contestualmente alle modifiche dei requisiti, della progettazione e dell'implementazione.

Al termine di ciascun incremento, il team verifica la correttezza, la completezza, la chiarezza e la coerenza della documentazione rispetto allo stato del software.

La documentazione definitiva viene revisionata collegialmente e consegnata secondo le modalità e le scadenze stabilite dal docente.

## 5. Management Activities (Attività di gestione)

- **Incontri di allineamento:** incontri indicativamente settimanali, online o in presenza, per verificare lo stato di avanzamento, risolvere eventuali problematiche e pianificare le attività successive.
- **Monitoraggio:** il Project Manager, in collaborazione con il team, verifica l'avanzamento delle attività e il raggiungimento delle milestone previste dal Project Plan.
- **Tracciabilità:** le attività svolte e le modifiche apportate vengono documentate mediante messaggi di commit, Issues e Pull Request su GitHub.
- **Verifica dei contributi:** monitoraggio dei contributi individuali per favorire una distribuzione equilibrata del lavoro.
- **Obiettivi e priorità:** viene attribuita priorità al soddisfacimento dei requisiti obbligatori, al rispetto delle scadenze e alla qualità del software, considerando il tempo e le risorse disponibili.
- **Azioni correttive:** in caso di ritardi significativi, il team valuta collegialmente la redistribuzione delle attività e l'eventuale aggiornamento della pianificazione.

---

## 6. Potential Risks (Rischi potenziali)

Durante lo sviluppo di *InvestigativeSystem* vengono identificati i potenziali rischi organizzativi, tecnici e progettuali, valutandone la probabilità di accadimento, l'impatto sul progetto e le relative misure di gestione.

| Rischio | Probabilità | Impatto | Misure di gestione |
|---|---|---|---|
| Sottostima dei tempi di sviluppo | Alta | Alto | Verifica periodica dell'avanzamento, revisione delle priorità e redistribuzione delle attività. |
| Requisiti incompleti o poco chiari | Media | Alto | Analisi collegiale dei requisiti, simulazione di scenari d'uso e riesame al termine degli incrementi. |
| Problemi di integrazione tra componenti | Media | Alto | Definizione condivisa delle interfacce, integrazione progressiva e testing durante ciascun incremento. |
| Indisponibilità temporanea di un membro | Media | Medio | Condivisione delle conoscenze e redistribuzione temporanea delle attività. |
| Conflitti nella gestione delle versioni | Media | Medio | Utilizzo di branch dedicati, sincronizzazione del repository e revisione delle modifiche prima dell'integrazione. |
| Incoerenza tra documentazione e implementazione | Media | Alto | Aggiornamento contestuale della documentazione e verifica al termine di ciascun incremento. |
| Eccessiva complessità delle funzionalità | Media | Alto | Definizione delle priorità e valutazione delle funzionalità aggiuntive in relazione alle risorse disponibili. |

I rischi vengono riesaminati durante gli incontri periodici del team e, qualora necessario, vengono adottate misure correttive e aggiornate le attività pianificate.
---

## 7. Staffing (Personale)

Il progetto viene svolto dai quattro membri del team, coinvolti dalla fase preliminare fino alla consegna finale, secondo i ruoli e le responsabilità definiti nella sezione 3.

Le competenze richieste durante lo svolgimento del progetto riguardano:

- Gestione e pianificazione del progetto.
- Ingegneria dei requisiti.
- Modellazione UML, architettura e progettazione del software.
- Programmazione Java, sviluppo di interfacce grafiche e gestione della persistenza.
- Gestione della configurazione e delle versioni.
- Testing e valutazione della qualità del software.

Tutti i membri partecipano alle diverse attività previste dal modello iterativo-incrementale, contribuendo principalmente secondo le responsabilità assegnate e fornendo supporto reciproco.

Non è previsto il coinvolgimento di personale esterno.

La distribuzione temporale delle attività e il relativo impegno in ore vengono definiti nella sezione 11 – Budget and Schedule.

---

## 8. Methods and Techniques (Metodi e tecniche)

### Ingegneria dei requisiti

I requisiti del sistema vengono individuati attraverso lo studio del dominio investigativo, la simulazione di scenari d'uso e il confronto tra i membri del team.

Vengono definiti e documentati i requisiti funzionali e non funzionali, utilizzando i diagrammi dei casi d'uso per rappresentare le interazioni tra gli utilizzatori e il sistema.

### Progettazione e modellazione

La progettazione segue un approccio orientato agli oggetti, utilizzando la notazione UML e lo strumento StarUML v5.

L'architettura del sistema viene descritta mediante almeno due viste architetturali e l'applicazione viene organizzata secondo il pattern Model-View-Controller (MVC).

Vengono applicati i principi di information hiding e almeno due design pattern affrontati durante il corso, individuati durante la progettazione in funzione delle esigenze del sistema.

Dal diagramma delle classi viene generata una prima versione del codice Java mediante StarUML.

### Implementazione

Per lo sviluppo vengono utilizzati:

- **Ambiente di sviluppo:** Eclipse IDE.
- **Linguaggio di programmazione:** Java.
- **Interfaccia grafica:** JavaFX e FXML, con Scene Builder.
- **Gestione della persistenza:** database embedded H2.
- **Gestione delle dipendenze:** Apache Maven mediante il file `pom.xml`.
- **Logging:** Log4j.
- **Testing:** JUnit 5.

L'implementazione avviene progressivamente secondo gli incrementi funzionali definiti nella sezione 2.

### Gestione della configurazione e della documentazione

Il controllo delle versioni e la gestione delle modifiche avvengono mediante Git e GitHub, secondo le procedure definite nella sezione 4.

La documentazione tecnica viene prodotta progressivamente e aggiornata in funzione delle modifiche ai requisiti, alla progettazione e all'implementazione.

### Integrazione e testing

Per ciascun incremento vengono verificati e integrati progressivamente i componenti della logica applicativa e della persistenza, ai quali viene successivamente integrata l'interfaccia grafica. Viene quindi verificato il funzionamento complessivo delle funzionalità realizzate.

Il testing viene svolto sui computer dei membri del team, utilizzando JUnit 5 per i test di unità e un database di prova contenente esclusivamente dati fittizi.

Vengono inoltre effettuati test di integrazione e verifiche funzionali per controllare il corretto funzionamento complessivo del sistema.

In assenza di utilizzatori reali, il team simula scenari d'uso per verificare la conformità del software ai requisiti definiti, adottando una procedura di accettazione interna.

Al termine di ciascun incremento vengono verificati i risultati ottenuti e la corretta integrazione con gli incrementi precedenti.
---
## 9. Quality Assurance (Garanzia della qualità)

La garanzia della qualità viene perseguita durante l'intero processo di sviluppo, attraverso la verifica del rispetto degli standard e delle procedure definite nella sezione 4 e della conformità del software ai requisiti stabiliti.

### Organizzazione

Il membro incaricato del coordinamento delle attività di testing e qualità opera in collaborazione con gli altri componenti del team.

Tutti i membri partecipano alle attività di verifica, adottando la revisione reciproca per garantire, per quanto possibile, la separazione tra sviluppo e controllo.

### Procedure di garanzia della qualità

- **Revisione del codice:** verifica delle modifiche mediante Pull Request e Code Review prima dell'integrazione nel branch principale.
- **Revisione della documentazione:** verifica della correttezza, della completezza e della coerenza tra requisiti, diagrammi UML e implementazione.
- **Analisi statica:** utilizzo di SonarLint, PMD e Stan4J per individuare potenziali problemi nel codice e valutarne la qualità e la struttura.
- **Analisi dinamica:** esecuzione dei test di unità mediante JUnit 5, dei test di integrazione e delle verifiche funzionali.
- **Azioni correttive:** risoluzione dei problemi individuati ed eventuali attività di refactoring, seguite da ulteriori verifiche.

Al termine di ciascun incremento vengono valutati i risultati ottenuti e la conformità del software ai requisiti definiti.

I risultati significativi delle attività di testing, analisi della qualità e refactoring vengono riportati nella relativa documentazione di progetto.
---

## 10. Resources (Risorse)

### Risorse hardware

Per lo sviluppo e il testing del software vengono utilizzati i computer personali dei quattro membri del team, dotati delle risorse di elaborazione, memoria e archiviazione necessarie allo svolgimento delle attività.

Non è previsto l'utilizzo di server dedicati o di infrastrutture informatiche aggiuntive.

### Risorse software

Vengono utilizzati gli strumenti e le tecnologie definiti nelle sezioni 8 e 9, necessari per le attività di modellazione, progettazione, implementazione, testing e analisi della qualità.

Per la gestione della configurazione e la collaborazione vengono utilizzati Git e GitHub. La comunicazione tra i membri avviene mediante WhatsApp, Microsoft Teams e incontri in presenza.

### Risorse formative e informative

Il team utilizza il materiale didattico del corso, la documentazione tecnica ufficiale degli strumenti adottati e fonti pubbliche relative al dominio investigativo.

### Risorse umane

I quattro membri del team partecipano alle attività previste durante l'intera durata del progetto, secondo i ruoli e le responsabilità definiti nella sezione 3 e le competenze indicate nella sezione 7.

### Disponibilità delle risorse

La disponibilità e la corretta configurazione degli strumenti necessari vengono verificate durante la fase preliminare e, ove necessario, prima dell'inizio delle attività dei singoli incrementi.
---

## 11. Budget and Schedule (Budget e pianificazione temporale)

### Budget

Non sono previsti costi economici aggiuntivi per la realizzazione del progetto, in quanto saranno utilizzati dispositivi personali e strumenti software gratuiti.

Si prevede un impegno complessivo di 160 ore di lavoro, corrispondenti a circa 40 ore per ciascun membro del team, così ripartite:

- **Analisi dei requisiti e progettazione (esclusa la modellazione UML):** 54 ore (33,75%).
- **Modellazione UML:** 58 ore (36,25%).
- **Implementazione, testing, gestione del progetto e altre attività:** 48 ore (30%).

Complessivamente, il 70% delle ore previste sarà dedicato alla specifica dei requisiti, alla modellazione e alla progettazione del sistema.

### Pacchetti di lavoro e pianificazione temporale

La pianificazione è articolata in scadenze settimanali, coerentemente con il modello di processo iterativo-incrementale adottato.

| Periodo | Attività previste | Requisiti e progettazione (escluso UML) | UML | Altre attività | Totale | Milestone |
|---|---|---:|---:|---:|---:|---|
| 28/12 – 03/01 | Completamento del Project Plan, analisi generale dei requisiti, diagramma dei casi d'uso e predisposizione dell'ambiente di sviluppo. | 14 h | 10 h | 4 h | 28 h | — |
| 04/01 – 10/01 | Progettazione generale, modellazione UML, definizione dell'architettura, individuazione dei design pattern, generazione iniziale del codice e configurazione del progetto Maven. | 10 h | 14 h | 4 h | 28 h | M1 |
| 11/01 – 17/01 | Incremento 1: analisi, modellazione, implementazione e testing della gestione dei casi investigativi e delle persone coinvolte. | 10 h | 12 h | 8 h | 30 h | M2 |
| 18/01 – 24/01 | Incremento 2: analisi, modellazione, implementazione e testing della gestione dei reperti, della catena di custodia e delle analisi scientifiche. | 10 h | 12 h | 8 h | 30 h | M3 |
| 25/01 – 31/01 | Incremento 3: analisi, modellazione, implementazione e testing delle ipotesi investigative e dei collegamenti trasversali. | 10 h | 10 h | 8 h | 28 h | M4 |
| 01/02 – 07/02 | Testing complessivo, analisi della qualità del codice, eventuale refactoring, revisione finale della documentazione e preparazione della consegna. | 0 h | 0 h | 16 h | 16 h | M5 |
| **Totale** | | **54 h** | **58 h** | **48 h** | **160 h** | |

### Percorso critico

Considerando le dipendenze tra le fasi e gli incrementi, si individua preliminarmente la seguente sequenza critica:

Fase preliminare → Incremento 1 → Incremento 2 → Incremento 3 → Fase conclusiva.

Un eventuale ritardo nel completamento di una fase potrebbe influire sulle tempistiche delle attività successive.

### Monitoraggio del budget e delle scadenze

Durante gli incontri settimanali il team verificherà l'avanzamento delle attività, l'impegno sostenuto e il rispetto delle scadenze.

Le stime e la pianificazione potranno essere aggiornate in funzione delle necessità emerse durante lo sviluppo, garantendo il rispetto delle scadenze di consegna stabilite dai docenti.

---

## 12. Changes (Gestione delle modifiche)

Durante lo sviluppo del progetto, eventuali modifiche ai requisiti, alla progettazione, all'architettura o alla pianificazione saranno discusse e valutate collegialmente dal team.

Le modifiche significative saranno gestite secondo la seguente procedura:

1. Proposta della modifica e relativa motivazione.
2. Valutazione dell'impatto sui requisiti, sulla progettazione, sull'implementazione e sulle tempistiche.
3. Approvazione, rifiuto o rinvio della modifica da parte del team.
4. Implementazione delle modifiche approvate mediante branch dedicati e successiva integrazione tramite Pull Request e Code Review.
5. Aggiornamento del codice, dei diagrammi UML, della documentazione e del Project Plan, ove necessario.

Le modifiche significative saranno tracciate mediante GitHub Issues, mentre gli interventi ordinari saranno documentati attraverso i messaggi di commit e le Pull Request.

## 13. Delivery (Consegna e Deployment)

Il **Progetto** verrà consegnato **almeno 1 mese prima** dell'esame mediante apertura di una Issue su GitHub. inoltre il software e la relativa documentazione finale, verrano completati e caricati su GitHub almeno 5 giorni prima della presentazione orale.

**Materiali di consegna**:
  - **documenti**: Relazione finale in PDF, progetto StarUML e diagrammi UML, il file README.md con istruzioni per avviare il software.
  - **codice**: Progetti Eclipse / Maven, completi di file, sorgenti e test.

**Modalità di Presentazione:** Testing dell'app dal vivo dell'applicativo in esecuzione da Eclipse e presentazione tramite slide basate sul template ufficiale del corso.
