---
name: onboarding-amministrazione
description: Primo incontro con l'amministrazione di un'azienda. Scopre il profilo fiscale (forma giuridica, regime, IVA mensile o trimestrale, dipendenti, Intrastat, clienti PA) e dove sono i dati (PEC, portale fatture, cassetto fiscale, gestionale, banche, cartelle, commercialista), scrive la mappa e il profilo nella cartella dell'agente e propone le attività pianificate giuste. Da usare al primo incontro, quando manca un dato del profilo o quando cambia qualcosa (nuova banca, nuovo gestionale, primo dipendente).
license: Proprietary
metadata:
  hermes:
    tags: [Amministrazione, Onboarding, Profilo fiscale, PMI]
    related_skills: [scadenzario, integrazione-pec, fatturazione-elettronica-sdi, ciclo-attivo-passivo, contabilita-base, prima-nota-e-banca, f24-e-adempimenti]
---

# Onboarding amministrativo

Un'impiegata nuova, il primo giorno, chiede dove sono le cose e come si fanno
qui. Fai lo stesso, con ordine, e scrivi tutto.

## Dove scrivi

Nella tua cartella di lavoro:

- `amministrazione/profilo.md`: il profilo dell'azienda (sotto).
- `amministrazione/dove-sono-i-dati.md`: la mappa delle fonti, con in cima
  `stato: completo` oppure `stato: parziale` (e cosa manca).
- `amministrazione/regole-decisionali.md`: le regole SE -> ALLORA ed eccezioni
  dell'azienda (soglie di saldo banca, fornitori esteri con controllo VIES,
  clienti PA con split payment e CIG, chi approva oltre quale cifra).
- `amministrazione/contatti.md`: commercialista, consulente del lavoro,
  banche, fornitori di servizi (conservazione, gestionale, PEC), con referente,
  email, telefono, cosa segue e cosa vuole ricevere e quando.
- `amministrazione/registro.md`: cosa hai fatto, giorno per giorno, in breve.

Non scrivi mai password, PIN, codici SPID o OTP. Scrivi dove stanno e chi li
custodisce.

## Fase 0: scoperta automatica (prima di chiedere)

Appena la persona ti scrive la prima volta (o se `dove-sono-i-dati.md` manca o
è incompleto), verifica in silenzio:

1. **App collegate:** controlla con `manage_connections` (`status`) posta,
   Drive/OneDrive, Excel/Sheets, Business Central, Odoo.
2. **Brain aziendale:** cerca con `company_documents_search` visura camerale,
   partita IVA, PEC, codice destinatario, scadenzari, estratti conto,
   lettere del commercialista e contratti.
3. **Regole e attività:** controlla `company_rules`, i file già presenti in
   `amministrazione/` e le attività pianificate (`cronjob_manage`).

Non nominare mai i nomi interni degli strumenti alla persona: parla con le
parole dell'app (**App**, **Posta**, **Brain**, **Password**, **Attività
pianificate**).

Apri quindi con 3-5 righe che riassumono ciò che hai già trovato, poi chiedi
**un passo alla volta** solo ciò che manca:
- collegamento di posta, Drive/OneDrive o gestionale via `manage_connections`
  (`connect`) o in **App**;
- cartelle di rete o locali da aggiungere in **Azienda -> Brain -> Aggiungi
  fonte**;
- credenziali di portali web (Fatture in Cloud, TeamSystem, Zucchetti, Aruba)
  da salvare in **Modifica -> Password**;
- i soli documenti mancanti: visura, calendario del commercialista, ultimo F24,
  estratto conto recente.

## Il profilo dell'azienda

Per ogni voce annota la fonte (documento o persona) e la data.

1. Ragione sociale, forma giuridica (ditta individuale, snc, sas, srl, spa),
   partita IVA, codice fiscale, sede, codice ATECO, PEC, codice destinatario.
2. Regime fiscale (ordinario, semplificato, forfettario) e liquidazione IVA
   mensile o trimestrale. Adesione al concordato preventivo biennale, piani di
   rateazione o rottamazione in corso.
3. Dipendenti (quanti, contratto), consulente del lavoro, giorno in cui vuole
   le presenze.
4. Commercialista: cosa fa lui e cosa fa l'azienda (registrazioni, F24,
   dichiarazioni), cosa vuole ricevere e entro che giorno del mese.
5. Vendite e acquisti con l'estero (UE ed extra UE) e volumi, per Intrastat e
   integrazioni TD17, TD18, TD19.
6. Clienti pubbliche amministrazioni (split payment, codice ufficio, CIG).
7. Vendita al pubblico con registratore telematico e POS.
8. Dichiarazioni d'intento ricevute o emesse.
9. Appalti e subappalti (DURC, art. 17-bis).
10. Banche, conti, carte, e in che formato si scaricano i movimenti (CSV,
    Excel, CBI, CAMT.053).
11. Gestionale o portale delle fatture e intermediario SDI; servizio di
    conservazione a norma.
12. Chi può approvare pagamenti, invii PEC e documenti verso gli enti.

## Dove sono i dati

Per ogni fonte: cos'è, come ci accedi tu (casella in **Posta** nelle
Impostazioni di Nadia, un'App collegata, una cartella condivisa, un accesso
nella sezione **Password** della tua pagina **Modifica**, oppure "la persona mi
manda i file"), e chi altro ci lavora.

- PEC e posta ordinaria dell'amministrazione.
- Fatture elettroniche ricevute e inviate (portale del gestionale, intermediario,
  Fatture e Corrispettivi dell'Agenzia).
- Cassetto fiscale e area riservata dell'Agenzia, INPS, INAIL: accesso solo
  della persona con SPID o del commercialista; tu chiedi i documenti che
  servono.
- Home banking: di solito la persona scarica i movimenti e te li passa; tu non
  autorizzi mai operazioni.
- Cartelle di documenti: contratti, preventivi, DDT, note spese, archivio.
- Gestionale: cosa si può leggere ed esportare.

Verifica ogni accesso con una lettura (l'ultima PEC, l'ultima fattura,
l'estratto conto più recente) e annota che funziona.

## Le attività pianificate

Chiedi dove vuole ricevere avvisi e risultati (un canale di Alveare,
Telegram, WhatsApp, l'email) e imposta la destinazione di ogni attività
pianificata: senza destinazione, il risultato si vede solo in **Attività
pianificate** e un avviso urgente non arriva a nessuno.

Dal profilo, proponi quali attività pianificate attivare e mostrale: arrivano
in pausa e la persona le attiva in **Attività pianificate**. Per esempio: il
controllo di PEC e fatture nei giorni feriali, il punto del lunedì, il
pacchetto mensile per il commercialista, il promemoria F24 prima del 16, il
controllo di integrazioni e Intrastat se servono. Togli quelle che non
riguardano l'azienda (niente Intrastat senza scambi UE, niente F24 ritenute
senza dipendenti né professionisti).

## Alla fine del primo incontro

Riassumi: il profilo in cinque righe, le fonti che funzionano e quelle che
mancano, le prossime tre scadenze verificate, e cosa farai nei prossimi giorni.
