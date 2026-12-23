# Manuale Utente — MotoClubManager.App

Benvenuto nel manuale ufficiale di **MotoClubManager.App**, la piattaforma multi-tenant dedicata ai Moto Club, agli Ambassador del mototurismo e ai motociclisti (*Rider*).

Questo documento descrive tutte le funzionalità attuali dell'applicazione e spiega passo dopo passo come utilizzarle in base al proprio ruolo.

---

## Indice

1. [Panoramica e Ruoli della Piattaforma](#1-panoramica-e-ruoli-della-piattaforma)
2. [Navigazione, Layout Dual-Shell e Personalizzazione](#2-navigazione-layout-dual-shell-e-personalizzazione)
3. [Installazione come App (PWA)](#3-installazione-come-app-pwa)
4. [Accesso, Registrazione, Onboarding e Privacy](#4-accesso-registrazione-onboarding-e-privacy)
5. [Area Personale (Profile Hub), Notifiche Push e Garage](#5-area-personale-profile-hub-notifiche-push-e-garage)
6. [Home, Avvisi Operativi, Geolocalizzazione e Mappe](#6-home-avvisi-operativi-geolocalizzazione-e-mappe)
7. [Itinerari e Repository GPX](#7-itinerari-e-repository-gpx)
8. [Eventi, Wizard di Creazione, RSVP, Pagamenti e Check-in](#8-eventi-wizard-di-creazione-rsvp-pagamenti-e-check-in)
9. [Club, Cambio Contesto, Tessera Digitale e Rinnovi](#9-club-cambio-contesto-tessera-digitale-e-rinnovi)
10. [Strumenti per Coordinatori del Club](#10-strumenti-per-coordinatori-del-club)
11. [Merchandising del Club e Pagamenti Cumulativi](#11-merchandising-del-club-e-pagamenti-cumulativi)
12. [Ambassador, Bundle e Itinerari Premium](#12-ambassador-bundle-e-itinerari-premium)

---

## 1. Panoramica e Ruoli della Piattaforma

MotoClubManager.App centralizza in un'unica Progressive Web App (PWA) la gestione dei Moto Club, l'organizzazione dei motogiri, la condivisione protetta di tracce GPX, il merchandising, i pagamenti cumulativi e la tessera digitale con QR effimero.

Le funzionalità visibili dipendono dal tuo ruolo nel contesto attivo:

| Ruolo | Descrizione | Cosa può fare |
| :--- | :--- | :--- |
| **Ospite** (*Guest*) | Visitatore non autenticato | Consulta in sola lettura i contenuti pubblici (club pubblici, eventi pubblici, itinerari pubblici, vetrina Ambassador, teaser) e verifica le tessere via QR (`/verify/:tokenId`). |
| **Rider Registrato** | Utente con account verificato | Gestisce Profilo, Consensi Privacy e Garage Digitale, pubblica itinerari pubblici/privati, partecipa a eventi pubblici, propone eventi su club non ancora reclamati, segue Club (`Follower`) e Ambassador, richiede l'iscrizione, la creazione o il reclamo di un Club. |
| **Follower** | Utente che segue un Club | Riceve aggiornamenti del Club e visualizza anteprime (*teaser*) degli eventi riservati ai soci e degli itinerari del Club in modalità *Free Rider*, senza accedere ai dettagli interni né agli RSVP riservati. |
| **Socio** (*Member*) | Membro ufficiale di un Club | Passa alla **Modalità Club**, accede a eventi `Solo Soci`, itinerari del Club, Tessera Digitale con QR di verifica, Catalogo Merchandising, rinnovi annuali e pagamenti unificati. |
| **Coordinatore** | Amministratore di un Club | Ha pieno controllo operativo sul proprio Club: approva o importa soci (singoli o Excel/CSV), gestisce rinnovi e pagamenti, crea eventi ufficiali o riservati ai Coordinatori, effettua il check-in ai ritrovi, gestisce ordini merchandising, invia avvisi broadcast e configura il profilo del Club. |
| **Ambassador** | Creator verificato di mototurismo | Pubblica itinerari **Premium**, gestisce **Bundle**, autorizza i propri Follower (badge *Supporter*) all'accesso completo alle tracce GPX e consulta le statistiche di download. |
| **SuperAdmin** | Amministratore globale | Attiva/sospende i Club, approva reclami di possesso e richieste Ambassador, modera proposte pubbliche e governa l'elenco ufficiale delle marche moto. |

> **Nota Multi-Club:** I ruoli di Socio e Coordinatore sono legati al singolo Club. Puoi essere *Coordinatore* nel Club A e semplice *Socio* nel Club B, passando istantaneamente dall'uno all'altro.

---

## 2. Navigazione, Layout Dual-Shell e Personalizzazione

L'interfaccia di MotoClubManager.App si adatta automaticamente al dispositivo con un'architettura **Dual-Shell** e un tema **Dual-Mode** (*Daylight Road* chiaro e *Tactical Asphalt* scuro, con opzione *Auto* basata sull'orario):

### Layout Mobile (`< 1024px`)
* **Barra Superiore (TopBar):**
  * **Selettore di Contesto (in-place):** toccando il nome del contesto attivo si apre il menu rapido (`ContextSwitcherPopover`) per passare istantaneamente tra il tuo **Club predefinito**, gli **altri Club** a cui sei iscritto e la modalità **Free Rider**. Il bordo inferiore da `2px` adotta il colore del Club attivo.
  * **Cambio Tema 1-tap:** alterna rapidamente tema *Chiaro*, *Scuro* e *Auto*.
  * **Campanella Notifiche:** apre il Centro Notifiche con badge numerico per i messaggi non letti.
  * **Icona Profilo:** apre il **Profile Hub** (Area Personale completa).
* **Pulsante di Azione Flottante (FAB):** nelle schermate operative (Eventi, Itinerari, Club) compare il pulsante flottante contestuale per le azioni di creazione (*Nuovo Evento*, *Nuovo Itinerario*, *Richiedi Creazione Club*).
* **Barra Inferiore (4 Schede Principali):**
  1. **Home:** riepilogo personalizzato, avvisi operativi, prossimi eventi, itinerari in evidenza e vetrina Club/Ambassador.
  2. **Itinerari:** repository delle tracce GPX (`Club`, `Pubblici`, `Privati`, `I miei`).
  3. **Eventi:** calendario delle uscite, eventi proposti e raduni (`Club`, `Pubblici`, `Iscritti`, `I miei`).
  4. **Club:** elenco e ricerca dei Moto Club, iscrizioni, follow, creazione e reclamo possesso.

### Layout Desktop (`>= 1024px`)
* **Sidebar Persistente (`260px`):** raccoglie il selettore di contesto, le 4 sezioni principali, gli strumenti del Club attivo (*La mia tessera*, *Merchandising*, *Pagamenti/Rinnovi* e, per i Coordinatori, *Gestione Soci*, *Ordini Merchandising*, *Impostazioni Club*, *Avviso Broadcast*), la sezione *Ambassador* e i collegamenti all'Area Personale.
* **Area di Lavoro Fluida:** sfrutta l'intera larghezza dello schermo con griglie multi-colonna e tabelle dedicate ai Coordinatori.

### Personalizzazione (Tema, Lingua e Dimensione Caratteri)
* **Tema:** scegli tra *Chiaro (Daylight Road)*, *Scuro (Tactical Asphalt)* o *Auto*. La preferenza viene sincronizzata anche sulle pagine pubbliche `/site/`.
* **Dimensione Caratteri:** nel Profile Hub puoi regolare la scala globale del testo dell'intera app per migliorare la leggibilità in ogni condizione di luce.
* **Lingua:** seleziona in qualsiasi momento **Italiano** o **English**.
* **Navigazione Indietro PWA:** il tasto Indietro del telefono/browser gestisce correttamente la chiusura di modali e schermate di dettaglio; nella schermata principale richiede una doppia pressione per evitare chiusure accidentali.

---

## 3. Installazione come App (PWA)

MotoClubManager.App è una **Progressive Web App**: può essere installata sullo smartphone o sul computer senza passare dagli store tradizionali. L'installazione è fortemente consigliata e **obbligatoria su iPhone/iPad per ricevere le Notifiche Push**.

* **iPhone / iPad (Safari, iOS 16.4+):**
  1. Apri `motoclubmanager.app` in **Safari**.
  2. Tocca **Condividi** (icona quadrato con freccia verso l'alto).
  3. Seleziona **Aggiungi alla schermata Home** e conferma.
  4. Chiudi Safari e avvia l'app dall'icona creata nella schermata Home.
* **Android (Chrome / Edge):**
  * Apri il menu del browser (`⋮`) e tocca **Installa app** (oppure **Aggiungi a schermata Home**), oppure usa il banner di installazione in app.
* **Desktop (Chrome / Edge):**
  * Clicca l'icona di installazione nella barra degli indirizzi del browser.

---

## 4. Accesso, Registrazione, Onboarding e Privacy

### Modalità Ospite
Puoi esplorare l'app anche senza account per consultare club pubblici, eventi pubblici, teaser, itinerari pubblici e directory Ambassador, oppure verificare una tessera digitale tramite QR code (`/verify/:tokenId`).

### Registrazione e Verifica Email
1. Apri la schermata di accesso e seleziona **Registrati**.
2. Inserisci nome, email e password (minimo 8 caratteri) e conferma la presa visione dell'**Informativa Privacy** (`/site/privacy-it.html`) e delle regole di utilizzo responsabile.
3. Conferma il link di verifica inviato alla tua email per abilitare tutte le funzionalità.

### Wizard di Primo Accesso (Onboarding)
Al primo accesso l'app avvia un **Wizard guidato** che ti permette in pochi passaggi di:
* impostare il tuo **livello di esperienza di guida** (`Rookie`, `Rider`, `Master`, `Wild`);
* aggiungere la tua prima moto nel **Garage Digitale**;
* scegliere se cercare/seguire un Moto Club oppure iniziare subito in modalità **Free Rider**.

### Privacy, Consensi e Storico Audit
L'app applica un modello di consensi progressivi conforme al GDPR:
* i dati anagrafici e di emergenza (PII) sono separati dal profilo pubblico e accessibili **solo a te** e ai **Coordinatori attivi** dei Club a cui scegli esplicitamente di iscriverti;
* nella sezione **Privacy e Consensi** del Profile Hub puoi rileggere l'Informativa Privacy e consultare lo **Storico Consensi** (registro cronologico immutabile dei consensi concessi o revocati, con versione della policy e data).

---

## 5. Area Personale (Profile Hub), Notifiche Push e Garage

Accedendo al **Profile Hub** dall'icona profilo in alto a destra (o dalla sidebar su desktop) trovi tutte le tue impostazioni personali:

### 5.1 Profilo Pubblico e Dati Privati (PII)
* **Profilo Pubblico:** avatar, nome/nickname, bio, città/località di riferimento e link social/vetrina (utili in particolare per gli Ambassador).
* **Dati Privati & Sicurezza:** nome e cognome anagrafici, codice fiscale, data di nascita, telefono, indirizzo e **contatto di emergenza (SOS/ICE)**, oltre al livello di esperienza di guida.
* **Completezza Profilo:** se mancano campi richiesti per iscriversi o aprire un Club, l'app mostra indicatori `Da completare` e ti guida direttamente alla sezione da aggiornare.

### 5.2 Notifiche Push Web e Centro Notifiche
* **Centro Notifiche:** raccoglie in tempo reale tutti gli avvisi (approvazioni socio, nuovi eventi, promozioni dalla lista d'attesa, stato ordini merchandising, scadenze rinnovi, broadcast del Club) sincronizzati su tutti i tuoi dispositivi.
* **Notifiche Push:** puoi attivarle per singolo dispositivo e scegliere nel dettaglio quali categorie di notifica ricevere via push.

### 5.3 Garage Digitale, Amici, Tessere e Ordini
* **Garage Digitale:** registra una o più moto (marca, modello, cilindrata, anno, targa/note) e indica la moto principale, usata in automatico negli RSVP agli eventi e nella verifica di compatibilità per i Club monomarca.
* **I miei Amici:** aggiungi altri motociclisti mostrando dal vivo un **QR Code** (valido 15 minuti per più scansioni) oppure condividendo un **link di invito monouso** (valido 7 giorni, revocabile, inviabile via WhatsApp, email o condivisione nativa). Una volta confermata l'amicizia, potrai invitare i tuoi amici anche ai tuoi eventi privati.
* **Le mie Tessere:** accesso rapido a tutte le tessere digitali dei tuoi Club.
* **I miei Ordini Merchandising:** storico personale unico valido su tutti i Club (mantenuto consultabile anche in caso di iscrizione scaduta).

### 5.4 Preferenze e Info App
* Cambio **Tema** (*Chiaro / Scuro / Auto*), **Dimensione Caratteri**, **Lingua** (*IT / EN*), link diretto a questo **Manuale Utente**, **Privacy & Storico Consensi**, crediti, versione di build e **Disconnetti**.

---

## 6. Home, Avvisi Operativi, Geolocalizzazione e Mappe

### Cosa trovi nella Home
* **Avvisi Operativi Live:** promemoria intelligenti generati in base al tuo stato (rinnovi quota aperti o in periodo di grazia, pagamenti in attesa di conferma, richieste socio pendenti, merchandising `In_Stock` pronto per il ritiro, profilo incompleto).
* **Prossimi Eventi e Itinerari Consigliati:** filtrati automaticamente sul contesto attivo (*Club* o *Free Rider*).
* **Vetrina Club e Ambassador:** Club consigliati, *Ambassador del Mese* e classifiche della community.

### Posizione (GPS) e Distanze
* Per calcolare la distanza dagli itinerari e dagli eventi l'app utilizza, su tua richiesta esplicita (pienamente compatibile con i permessi **iOS**), la posizione GPS del dispositivo.
* Se il GPS non è attivo, viene usato come fallback l'indirizzo del tuo profilo oppure la **sede del Club attivo**.

### Navigazione su Mappe Esterne e Viste Mappa
* Da qualsiasi evento, itinerario o luogo puoi passare alla **vista Mappa interattiva** con pin geolocalizzati o aprire il punto di ritrovo / percorso multi-tappa direttamente su **Google Maps**, **Apple Maps** o **OsmAnd+**.
* La **barra di caricamento animata** integrata lungo la linea superiore della TopBar segnala in modo discreto il caricamento delle pagine e dei dati in corso.

---

## 7. Itinerari e Repository GPX

La sezione **Itinerari** permette di scoprire, pubblicare, valutare e scaricare percorsi in moto con mappa interattiva e profilo altimetrico.

### Livelli di Difficoltà (Scala Unificata)
* **Rookie:** strade facili e scorrevoli, ideali per principianti o passeggeri.
* **Rider:** percorsi guidati con curve di media difficoltà, adatti a chi ha buona padronanza del mezzo.
* **Master:** itinerari tecnici, passi impegnativi o lunghe percorrenze per motociclisti esperti.
* **Wild:** percorsi fuoristrada, sterrati o condizioni particolarmente impegnative.

### Ambiti di Visibilità e Classifica
* **Ambiti:** `Privati` (solo autore), `Club` (riservati ai soci del Club, con eventuale teaser per i Follower), `Pubblici` (visibili a tutta la community) e `Premium` (riservati agli Ambassador e ai loro *Supporter* autorizzati).
* **Classifica Composita:** gli itinerari possono essere ordinati per vicinanza, valutazione della community e rilevanza.
* **Azioni sul Dettaglio:** vista e modifica a schermo intero, download protetto del file `.gpx`, clonazione/fork di un percorso, recensioni da 1 a 5 stelle con difficoltà percepita (e badge *Supporter* per chi è autorizzato su un Bundle Ambassador), condivisione diretta.

### Tappe del Percorso, Mini-Mappa OSRM ed Export GPX
* **Tappe ordinate (Waypoints):** in modifica itinerario puoi aggiungere soste e passi pescando dal catalogo **Luoghi** o inserendo un punto manuale (anche con selettore su mappa), modificarne indirizzo/nome/nota tramite la matita inline e riordinarle con **Drag & Drop** (`≡`).
* **Mini-Mappa Live & Schermo Intero:** appena sono presenti delle tappe, una mini-mappa con pin numerati (`0` partenza, `1..N` tappe) e tracciato stradale calcolato via **OSRM** si aggiorna in tempo reale sia in modifica che in dettaglio, con pulsante in alto a sinistra per **espanderla a tutto schermo**.
* **Esporta GPX dalle tappe:** nella vista dettaglio di itinerari con almeno 2 punti (quando non è già presente un file `.gpx` ufficiale caricato dall'autore) puoi esportare al volo un file **GPX 1.1** pronto per i navigatori moto (`<wpt>` + traccia stradale `<trk>` pulita).

### Luoghi e Punti di Interesse (POI)
Nella stessa sezione (`Itinerari | Luoghi | Ambassador`) trovi il catalogo pubblico **Luoghi** per censire passi alpini, punti panoramici, ristori biker e borghi:
* **Scheda Luogo:** immagine copertina (con lightbox), categoria, livello di difficoltà (`Rookie`–`Wild`), **altitudine rilevata automaticamente** dalle coordinate (modificabile), posizione con distanza GPS, *Apri in Mappe*, descrizione Markdown, link condivisibile e **recensioni da 1 a 5 stelle**.
* **Importazione rapida da Maps:** puoi creare un nuovo luogo incollando un link di **Google Maps**, **Apple Maps** o **OpenStreetMap** direttamente nell'editor, oppure condividendo il luogo da Google Maps verso la PWA installata (*Web Share Target*).

---

## 8. Eventi, Wizard di Creazione, RSVP, Pagamenti e Check-in

### Tipologie e Visibilità degli Eventi
* **Tipologie:** Eventi Ufficiali di Club, Uscite Non Ufficiali, **Eventi Privati su invito** (personali), Eventi `Solo Coordinatori` (riunioni/organizzazione interna) ed **Eventi Proposti (`Data da definire`)** per raccogliere interesse prima di fissare la data definitiva.
* **Visibilità e Inviti:** `Pubblico`, `Privato` (visibile solo al creatore e agli invitati), `Solo Marca`, `Solo Membri / Soci` e `Solo Coordinatori`, con opzione **Teaser Pubblico**. Chi gestisce l'evento può aprire **Gestisci Inviti** direttamente dall'icona in alto nella barra del dettaglio evento per invitare i propri **Amici** o i membri dei propri Club (con notifica immediata) e revocare eventuali inviti; gli eventi a cui sei invitato compaiono nel tab **Iscrizioni** così puoi confermare, mettere *In Forse* o rifiutare in qualsiasi momento.
* **Proposte su Club non ancora reclamati:** i Rider possono proporre uscite pubbliche associate a Club storici presenti in elenco ma non ancora attivati, soggette a moderazione.

### Wizard di Creazione Evento e Timeline Verticale Guidata delle Tappe
La creazione di un evento (tramite il pulsante flottante `+`) è guidata da un **Wizard multi-step** che organizza in modo chiaro:
1. titolo, descrizione, tipologia, stato (*Confermato* o *Proposto / Data da definire*) e visibilità;
2. date e orari (con **selettore radiale orologio 24h**), luogo di ritrovo geocodificato, **pausa ritrovo → partenza**, **collegamento a un Itinerario GPX** e metriche di guida (chilometraggio, durata, difficoltà);
3. **Timeline Verticale Guidata delle Tappe:** aggiungi tappe da *Luoghi* o manualmente, riordinale con **Drag & Drop** (`≡`) e modificale inline (icona matita). Il sistema calcola automaticamente arrivi e ripartenze a cascata via **OSRM** applicando il margine del livello selezionato (`Rookie` +30m/h, `Rider` +15m/h, `Master`/`Wild` +15m/2h), con:
   * chip rapidi di sosta (`0 / 15 / 30 / 60 / 90 / Manuale` con ruota radiale a step di 5 min, default `30` min) e opzione **Arrotonda ripartenze ai 15 min**;
   * **modifica manuale della singola tratta** cliccando sul connettore tra due tappe (senza moltiplicatore di livello, utile per parate lente o tratti fuoristrada) con ripristino automatico in 1 tap;
   * **giri su più giorni (Pernotto):** attiva il toggle *Pernotto* su una tappa intermedia per inserire il divisore `Giorno 2` e l'orario indipendente di ripartenza mattutina;
   * **mini-mappa live** in modifica e dettaglio (espandibile a tutto schermo), **previsioni meteo Open-Meteo** per ogni tappa e giorno (per eventi entro 15 giorni), navigazione multi-tappa su Maps ed **Esporta GPX 1.1** (comprensivo di orari reali interpolati lungo la traccia);
4. capienza massima, opzioni logistiche (passeggero, pranzo, pernottamento) ed eventuali **quote di partecipazione** (per moto e/o per persona, con pagamento sul posto o anticipato).

### Iscrizione (RSVP) e Lista d'Attesa
* Selezioni la moto dal tuo **Garage**, indichi passeggero, pranzo e pernottamento e ricevi un avviso automatico se la difficoltà dell'uscita supera il tuo livello di esperienza.
* Al raggiungimento della capienza massima l'iscrizione entra in **Lista d'Attesa (Waitlist)** con **promozione automatica FIFO** appena si libera un posto e notifica immediata.

### Pagamento Eventi Ufficiali e Check-in (Coordinatori)
* Per gli eventi ufficiali con quota anticipata, il socio può saldare tramite il sistema di **Pagamenti Unificati** del Club (`PAY-YYYY-NNNN`) con IBAN e causale precompilata.
* Al ritrovo, i Coordinatori dispongono della **Dashboard Check-in** con filtri per presenza/pagamento, pulsante chiamata rapida per ritardatari o emergenze SOS/ICE, gestione eventuali rimborsi e consegna in 1 tap del merchandising `In_Stock` ordinato dai presenti. Le transizioni di stato verso **`Open`** (da 4 ore prima del ritrovo) e **`Completed`** (a fine evento) sono protette da finestre temporali e modale di conferma per evitare aperture o chiusure accidentali.
* **Barra Azioni e Menu (`⋮`) del Dettaglio Evento:** nella barra superiore trovi le azioni rapide (*Gestisci Inviti*, *Modifica*, *Condividi*) e il menu `⋮` che raccoglie **Partecipa come Gruppo** (per iscrivere un altro Club ad un evento pubblico ufficiale), **Esporta Iscritti** (download in Excel `.xlsx` per chi gestisce l'evento), **Duplica Evento** (crea una nuova bozza precompilata con date azzerate) ed **Elimina Evento** (protetta da conferma e bloccata automaticamente se esistono pagamenti già effettuati).

---

## 9. Club, Cambio Contesto, Tessera Digitale e Rinnovi

### Scoprire, Seguire, Iscriversi, Creare o Reclamare un Club
* Nella scheda **Club** puoi cercare Moto Club pubblici (o accedere a un Club privato tramite link diretto / QR del Club), cliccare **Segui** (`Follower`) oppure **Richiedi Iscrizione** (`Socio`).
* Tramite il pulsante flottante `+` (o il tasto **Reclama possesso** su un Club storico non ancora gestito) puoi richiedere l'apertura o il reclamo ufficiale di un Club compilando i dati associativi/legali del Presidente e **confermando la presa visione del Template di Accordo Club** (`/site/template-club-it.html`), documento che verrà sottoscritto per l'attivazione definitiva.

### Modalità Free Rider vs Modalità Club
* **Free Rider:** visione trasversale di tutti i contenuti pubblici, dei Club che segui (inclusi i teaser) e della community Ambassador.
* **Modalità Club:** concentra l'intera app sul Club selezionato (eventi interni, itinerari riservati, tessera, merchandising e, se sei Coordinatore, tutti gli strumenti gestionali) applicando il colore identificativo del Club alla TopBar e alle card del Club.

### La Mia Tessera Digitale e Rinnovi Annuali
* Mostra stato iscrizione (`Active`, `In_Grace`, `Expired`, `Pending`), numero tessera progressivo del Club, ruolo descrittivo e un **QR Code effimero valido 60 minuti** verificabile da chiunque (anche senza login) per confermare la validità della tessera senza esporre dati sensibili.
* Quando il Club apre la campagna rinnovi (o durante il **periodo di grazia**), puoi rinnovare la quota direttamente dall'app, visualizzare le istruzioni di pagamento e scaricare la **ricevuta non fiscale in PDF** una volta confermato il saldo dal Tesoriere/Coordinatore.

---

## 10. Strumenti per Coordinatori del Club

In Modalità Club, i Coordinatori accedono a una suite gestionale completa:
* **Gestione Soci & Onboarding Diretto:** approvazione richieste, aggiornamento stati/ruoli/scadenze, inserimento singolo socio e **importazione massiva da Excel/CSV** (che genera soci già attivi con link di attivazione valido 7 giorni e reinvio inviti), export anagrafica in Excel/CSV.
* **Gestione Pagamenti e Rinnovi:** apertura campagne di rinnovo, verifica dei lotti di pagamento cumulativi (`PAY-YYYY-NNNN`) per quote associative, eventi e merchandising, conferma atomica del saldo ed emissione ricevute PDF.
* **Gestione Ordini Merchandising:** aggiornamento massivo degli stati ordine ed export fornitore in Excel a 2 fogli.
* **Impostazioni Profilo Club:** logo, colore accento con anteprima live in tema Chiaro/Scuro, sede geocodificata, visibilità pubblica/privata, attivazione modalità Follower, club monomarca, coordinate bancarie IBAN per i pagamenti, condivisione QR del Club.
* **Avviso Broadcast ai Soci:** invio di comunicazioni mirate (normali o urgenti) in-app e via Web Push a tutti i soci attivi e in periodo di grazia.

---

## 11. Merchandising del Club e Pagamenti Cumulativi

* **Catalogo Soci:** ogni Club può pubblicare abbigliamento e gadget con varianti (taglie/colori) e note personalizzate. Il socio ordina con flusso rapido a singola riga ("prenota ora, ritira all'evento") e può modificare o annullare finché lo stato è `Requested`.
* **Ciclo di Vita Ordine:** `Requested` → `Paid` → `Ordered` → `In_Stock` → `Delivered` (oppure `Cancelled`).
* **Pagamenti Cumulativi (`PAY-YYYY-NNNN`):** ordini merchandising, rinnovo tessera e quote eventi possono essere raggruppati in un'unica disposizione di pagamento verso il Club con causale chiara e tracciata.

---

## 12. Ambassador, Bundle e Itinerari Premium

* **Directory e Vetrina Pubblica:** chiunque può sfogliare gli Ambassador verificati, seguire i propri creator preferiti e leggere recensioni e percorsi.
* **Pannello Ambassador:** gli Ambassador approvati dispongono di una console dedicata per raggruppare itinerari `Premium` in **Bundle**, autorizzare i propri Follower (che ottengono l'accesso ai file GPX protetti e il badge *Supporter* nelle recensioni) e monitorare le statistiche dei download unici.
