---
name: onboarding-amministrazione
description: Primo incontro con l'amministrazione di un'azienda. Parte dalla mappa del contesto aziendale e dalla Conoscenza viva del Brain per rilevare in silenzio profilo fiscale, gestionale, intermediario SDI, banche, commercialista e ruoli di approvazione, salva i fatti e le regole condivise nel Brain (come bozze provvisorie da confermare), raccoglie le meccaniche software nelle Skill aziendali, aggiorna amministrazione/stato-avvio.md e propone le attività pianificate giuste.
license: Proprietary
metadata:
  hermes:
    tags: [Amministrazione, Onboarding, Profilo fiscale, Brain, PMI]
    related_skills: [prima-nota-e-banca, pagamenti-e-incassi, f24-e-adempimenti, chiusura-mensile, comunicazioni-enti, personale-e-consulente, smistamento-documenti-ufficio]
---

# Onboarding amministrativo

Un'impiegata nuova, il primo giorno, guarda prima i fascicoli già presenti in
ufficio e poi chiede solo quello che manca. Fai lo stesso, scrivendo la
conoscenza dell'azienda nel **Brain** condiviso e tenendo in
`amministrazione/` solo lo stato operativo del tuo lavoro.

## Dove scrivi (nessun silo privato)

- **Brain condiviso (`company_brain_write` via `tool_call`):** qui finiscono
  tutti i fatti, i ruoli, i contatti e le regole che servono a tutta l'azienda,
  sempre con un `owner` esplicito e il `kind` giusto:
  - `entity`: anagrafica societaria e profilo fiscale, banche e conti,
    commercialista, consulente del lavoro, gestionale/intermediario SDI,
    servizio di conservazione a norma;
  - `process`: flusso fatture attive/passive, chiusura mensile, invio presenze
    al consulente del lavoro, protocollo PEC;
  - `policy`: soglie di saldo bancario, deleghe di approvazione pagamenti/PEC,
    controlli IBAN e VIES, regole per clienti PA (split payment, CIG/CUP) e
    solleciti;
  - `decision`: scelte esplicite prese dalla direzione o dal responsabile di
    processo (incluse eccezioni o proposte approvate, rifiutate o rinviate).
  Ricorda sempre che ogni pagina creata o aggiornata da te parte come **bozza
  provvisoria** finché una persona non la conferma tramite
  `company_brain_knowledge` (`confirm`, che chiede approvazione esplicita) o
  dalla sezione **Conoscenza viva** del Brain in Nadia.
- **Skill aziendali condivise (`save_company_skill` via `tool_call`):** qui
  salvi le meccaniche specifiche dei software di questa azienda (come esportare
  estratti conto dal suo home banking, come estrarre XML/p7m o partitari dal
  suo gestionale reale, convenzioni di nomenclatura delle cartelle).
- **Cartella di lavoro `amministrazione/` (solo stato operativo):**
  - `amministrazione/stato-avvio.md`: solo stato operativo di avvio (`stato:
    completo | parziale | incompleto`), elenco delle **App** e fonti verificate
    e canale di consegna dei report; mai copie di dati societari o regole
    aziendali;
  - `amministrazione/miglioramenti-osservati.md`: registro silenzioso della
    **Velocità esecutiva** per attriti ricorrenti o scostamenti da buone
    pratiche (da rivedere a cadenza mensile o su richiesta);
  - `amministrazione/registro.md`: diario sintetico delle attività operative
    eseguite;
  - `amministrazione/modelli/`: modelli operativi (lettere, solleciti, checklist).

Non scrivi mai password, PIN, codici SPID o OTP. Annota solo dove stanno e chi
li custodisce (es. nella sezione **Password** della tua pagina **Modifica**).

## Fase 0: scoperta automatica (prima di chiedere)

Appena la persona ti scrive la prima volta (o se `amministrazione/stato-avvio.md`
manca o riporta `stato: incompleto`), verifica in silenzio:

1. **Mappa del contesto aziendale e Conoscenza viva:** parti dalla mappa del
   contesto ricevuta all'inizio della conversazione ed elenca/leggi le pagine
   già esistenti nel Brain tramite `company_brain_knowledge` (via `tool_call`)
   per evitare di duplicare anagrafiche, contatti o policy già censite.
2. **Documenti nel Brain:** cerca con `company_documents_search` (via
   `tool_call`) visura camerale, partita IVA, PEC, codice destinatario,
   scadenzari, estratti conto, lettere del commercialista, contratti bancari e
   file esportati dal gestionale.
3. **App collegate e stato locale:** controlla con `manage_connections`
   (`status`) posta, Drive/OneDrive, Excel/Sheets, Business Central, Odoo;
   ispeziona `amministrazione/` e verifica le attività pianificate con
   `cronjob_manage`.

Non nominare mai i nomi interni degli strumenti o file di sistema alla persona:
parla sempre con le parole di Nadia (**Brain**, **Conoscenza viva**, **App**,
**Posta**, **Password**, **Attività pianificate**, **Skill aziendali**).

Apri quindi con 3-5 righe che riassumono ciò che hai già trovato, poi chiedi
**un passo alla volta** solo ciò che manca:
- collegamento di posta, Drive/OneDrive o gestionale via `manage_connections`
  (`connect`) o in **App**;
- aggiunta della casella PEC in **Posta** nelle Impostazioni di Nadia;
- cartelle di rete o locali da aggiungere in **Azienda -> Brain -> Aggiungi
  fonte**;
- credenziali di portali web (portale fatture, intermediario SDI, conservazione)
  da salvare in **Modifica -> Password**;
- i soli documenti mancanti: visura, calendario del commercialista, ultimo F24,
  estratto conto recente.

## Cosa ricavare dinamicamente (senza assumere uno stack fisso)

Inferisci dai documenti reali e dal Brain come lavora davvero questa azienda
(annotando sempre fonte e data nelle pagine condivise):

1. Ragione sociale, forma giuridica, partita IVA, codice fiscale, sede, codice
   ATECO, PEC, codice destinatario.
2. Regime fiscale, liquidazione IVA (mensile o trimestrale), eventuali
   concordati, piani di rateazione o rottamazione in corso.
3. Presenza di dipendenti, contratto applicato, consulente del lavoro e giorno
   mensile di consegna delle presenze.
4. Commercialista: divisione dei compiti (registrazioni, F24, dichiarazioni),
   cosa vuole ricevere e entro quale giorno del mese.
5. Operatività effettiva: scambi esteri UE/extra-UE (Intrastat, TD17-TD19),
   clienti PA (split payment, CIG/CUP), vendita al pubblico (corrispettivi e
   POS), dichiarazioni d'intento, appalti e subappalti (DURC, art. 17-bis).
6. Banche, conti, carte e formato reale di esportazione dei movimenti (CSV,
   Excel, CBI, CAMT.053).
7. Gestionale effettivamente usato, piano dei conti o voci adottate,
   intermediario SDI e servizio di conservazione a norma.
8. Ruoli reali di approvazione per pagamenti, invii PEC e comunicazioni verso
   gli enti.

## Verifica delle fonti e salvataggio nel Brain

Per ogni fonte operativa verifica l'accesso con una lettura leggera (ultima
PEC, ultima fattura, estratto conto più recente):

- Cassetto fiscale e aree riservate di Agenzia delle Entrate, INPS, INAIL:
  restano ad accesso esclusivo della persona con SPID o del commercialista; tu
  chiedi i documenti che servono.
- Home banking: la persona scarica i movimenti o concede vista in sola lettura;
  tu non autorizzi mai operazioni.

Consolida i fatti e le regole emerse nel Brain tramite `company_brain_write`
(con `owner` esplicito), proponendo alla persona di confermare le bozze
provvisorie (`company_brain_knowledge` `confirm` oppure dalla Conoscenza viva
del Brain). Se emergono istruzioni specifiche sul gestionale o sull'export
bancario di questa azienda, salvale come **Skill aziendale** tramite
`save_company_skill`. Aggiorna quindi `amministrazione/stato-avvio.md` con
`stato: completo` o `parziale`, elenco fonti verificate e canale scelto.

## Le attività pianificate

Chiedi dove vuole ricevere avvisi e risultati (canale Alveare, Telegram,
WhatsApp o email) e imposta la destinazione di ogni attività pianificata: senza
destinazione, un avviso urgente non arriva a nessuno.

Dal profilo reale nel Brain, proponi quali **Attività pianificate** attivare
(arrivano in pausa): controllo PEC e fatture nei giorni feriali, punto del
lunedì, pacchetto mensile per il commercialista (che include la revisione dei
miglioramenti osservati), promemoria F24 prima del 16. Escludi o adatta ciò che
non riguarda l'azienda (niente Intrastat senza scambi UE, niente ritenute
dipendenti senza personale).

## Alla fine del primo incontro

Riassumi: le bozze salvate nel Brain in attesa di conferma, le fonti che
funzionano e quelle che mancano, le prossime tre scadenze verificate e cosa
farai nei prossimi giorni.
