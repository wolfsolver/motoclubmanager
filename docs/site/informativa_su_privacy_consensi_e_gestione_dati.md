# Privacy, Consensi e Gestione dei Dati

La presente sezione descrive come vengono gestiti i dati personali sulla piattaforma, in conformità al Regolamento (UE) 2016/679 (**GDPR**) e alla normativa italiana applicabile.

---

## 1. Localizzazione dei dati e conformità GDPR (Italia)
* **Residenza dei dati:** I dati personali sono trattati e ospitati su infrastruttura, server e gestione operativa localizzati in **Italia**, nel rispetto della normativa europea e nazionale in materia di protezione dei dati personali.
* **Ruolo della piattaforma:** La piattaforma opera in qualità di titolare del trattamento per le finalità tecniche e funzionali del servizio, inclusa la gestione dell'account, il supporto alla gestione/esportazione o stampa del **registro soci** per i Club, la facilitazione tecnica degli ordini di merchandising senza gestione economica e le funzioni opzionali attivate dall'utente.
* **Adesione e pagamenti esterni:** L'adesione associativa formale e la gestione economica (quote, pagamenti, incassi, rimborsi e relative responsabilità) avvengono all'esterno della piattaforma.

---

## 2. Modello a soglie progressive e tracciamento consensi
La piattaforma non richiede dati anagrafici o sensibili in fase di primo accesso (**logon**) e consente l'utilizzo delle funzionalità di base anche senza fornire tali dati.

Le conferme e le autorizzazioni vengono raccolte nei momenti pertinenti e tracciate in un registro di audit solo-inserimento (non modificabile e non cancellabile da client/utente), comprensivo di data/ora e versione del testo accettato:
* **Ingresso e uso responsabile (`TERMS_APP`):** al primo accesso l'utente dichiara l'impegno a utilizzare la piattaforma in modo lecito, corretto e responsabile, anche durante l'uso in moto, nel rispetto del Codice della Strada, delle leggi, degli altri utenti/Club e del buon senso, manlevando la piattaforma da responsabilità derivanti da comportamenti, itinerari, eventi o attività svolte dagli utenti o dai Club, e prende visione della presente informativa.
* **Inserimento dati personali (`PRIVACY_READ_AT_DATA_INPUT`):** quando l'utente decide di inserire i propri dati personali (nome, cognome, data e luogo di nascita, Codice Fiscale, numero di cellulare e contatti ICE opzionali), conferma di aver letto l'informativa e di averli forniti volontariamente.
* **Autorizzazione alla lettura da parte del Club (`CLUB_DATA_READ_AUTH`):** quando l'utente chiede di iscriversi a uno specifico Club, autorizza espressamente la visibilità/lettura dei dati personali già inseriti ai Coordinatori di quel Club; l'eventuale revoca viene registrata come nuovo evento di revoca (`revoked`).

---

## 3. Ruolo dei Club e dei Coordinatori (Titolari autonomi)
* **Club come titolari autonomi:** I singoli Club (ad esempio associazioni o ASD) sono soggetti giuridici distinti che operano come **titolari autonomi** per le proprie finalità associative e organizzative (gestione soci, assicurazioni, raduni, registro soci) e nominano autonomamente i propri **Coordinatori**.
* **Visibilità ai Coordinatori:** Nome, cognome, data e luogo di nascita, Codice Fiscale, numero di cellulare e contatti di emergenza **ICE** opzionali (Alias e numero di telefono) sono visibili **esclusivamente** ai Coordinatori attivi dei Club in cui l'utente ha lo stato di **socio** sulla piattaforma (mai ai Club seguiti solo come *Follower*).
* **Uscita dal Club o perdita della qualifica di socio:** Quando l'utente esce dal Club o perde la qualifica di socio sulla piattaforma, i Coordinatori **non accedono più** all'anagrafica aggiornata dell'utente in piattaforma. Eventuali copie già esportate o stampate nell'ambito del registro soci restano sotto la responsabilità del Club per proprie finalità amministrative e associative.

---

## 4. Ordini di merchandising, notifiche push e geolocalizzazione
* **Ordini di merchandising:** La piattaforma agisce esclusivamente come **contenitore e semplificatore tecnico** dell'ordine, senza gestire pagamenti né assumere responsabilità economiche, fiscali o commerciali su pagamenti, forniture o spedizioni, che restano esterni alla piattaforma.
* **Notifiche Web Push:** Le notifiche push sono erogate tramite **Cloudflare** e possono essere attivate o disattivate in qualsiasi momento sul dispositivo corrente senza condividere l'indirizzo email.
* **Geolocalizzazione volontaria:** La rilevazione della posizione avviene **esclusivamente su base volontaria** direttamente in app per consentire funzionalità richieste dall'utente, come trovare i Club vicini ed effettuare il check-in agli eventi.

---

## 5. Dati pubblici volontari, conservazione e backup (7 giorni)
* **Dati pubblici scelti dall'utente:** Informazioni come la **Bio**, i **link a siti esterni** o gli elementi del profilo pubblico sono alimentate deliberatamente dall'utente secondo le regole del servizio.
* **Rimozione dei dati e Registro Soci del Club:** Alla richiesta di cancellazione dell'account (anche tramite la funzionalità self-service in **Profilo → Privacy e consensi**), tutti i dati personali dell'account sulla piattaforma (inclusi contatti ICE, coordinate GPS di casa, intolleranze, garage, RSVP, recensioni e storico consensi) vengono cancellati immediatamente, mentre gli eventuali contenuti condivisi o pagamenti già saldati restano anonimizzati (*"Utente eliminato"*). Per i soli iscritti ufficiali (Soci/Tesserati) di un Club, i dati anagrafici obbligatori del registro soci vengono conservati come **snapshot** sul registro del Club (in stato *Sospeso*), che opera quale titolare autonomo del trattamento per gli obblighi associativi e amministrativi: per richiederne la rimozione dal libro soci occorre rivolgersi direttamente al Club interessato.
* **Backup:** I sistemi di backup adottano un **backup giornaliero con sovrascrittura settimanale**: i dati rimossi possono permanere nei sistemi di backup fino a un massimo di **7 giorni** prima della sovrascrittura.

---

## 6. Diritti dell'interessato e reclamo al Garante
L'utente può esercitare in ogni momento i diritti previsti dagli articoli 15–22 del GDPR (accesso, rettifica, cancellazione, limitazione, opposizione e portabilità, nei limiti di legge) tramite gli strumenti disponibili nell'account o contattando il gestore della piattaforma, e mantiene il diritto di proporre reclamo al **Garante per la protezione dei dati personali**.

> *Nota: il presente testo descrive l'impostazione operativa e tecnica della piattaforma; è attualmente in corso una revisione legale formale in vista della pubblicazione definitiva.*