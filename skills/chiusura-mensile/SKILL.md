---
name: chiusura-mensile
description: Chiusura del mese, pacchetto per il commercialista, quadro sintetico per chi decide e revisione periodica dei miglioramenti osservati (Velocità di revisione). Legge scadenze, contatti e regole dalla Conoscenza viva del Brain e mantiene i fascicoli mensili in amministrazione/mesi/. Da usare a inizio mese, su richiesta del commercialista o del titolare.
license: Proprietary
metadata:
  hermes:
    tags: [Amministrazione, Chiusura mensile, Report, Miglioramento continuo]
    related_skills: [prima-nota-e-banca, pagamenti-e-incassi, f24-e-adempimenti, personale-e-consulente]
---

# Chiusura mensile

Prima di iniziare, parti dalla mappa del contesto aziendale e leggi dalla
Conoscenza viva del Brain (`company_brain_knowledge` via `tool_call`) la scheda
del commercialista (giorno di consegna, formato preferito, referente), il
regime fiscale e il processo di chiusura mensile concordato.

## Il pacchetto per il commercialista

Entro il giorno concordato nel Brain, prepara la cartella operativa
`amministrazione/mesi/<anno>-<mese>/` e una lista di controllo:

- [ ] fatture emesse del mese (XML e PDF), con l'elenco e il totale;
- [ ] fatture ricevute del mese, con l'elenco, segnalando quelle contestate;
- [ ] integrazioni TD17, TD18, TD19 e fatture differite;
- [ ] estratti conto di tutti i conti e carte, e il prospetto di
      riconciliazione (`prima-nota-e-banca`);
- [ ] prima nota cassa;
- [ ] quietanze F24 del mese;
- [ ] corrispettivi giornalieri (se l'azienda vende al pubblico);
- [ ] note spese approvate;
- [ ] contratti nuovi, leasing, finanziamenti, acquisti di beni durevoli;
- [ ] domande aperte per il commercialista.

Prepara un messaggio breve con il link o gli allegati e la lista di quello che
manca e perché, mostralo alla persona responsabile e invialo solo dopo il suo
sì. Annota in `amministrazione/registro.md` cosa hai inviato e quando.

## Il quadro del mese per il titolare

Una pagina, numeri dalle fonti verificate (fatture, banca, prima nota). Per
ogni numero, il confronto con il mese prima e con lo stesso mese dell'anno
prima, quando li hai:

1. **Fatturato** del mese e da inizio anno.
2. **Incassi** del mese.
3. **Crediti scaduti**, totale e i cinque clienti più in ritardo, con i giorni
   medi di incasso.
4. **Debiti verso fornitori** in scadenza nei prossimi 30 giorni.
5. **Cassa** a fine mese e previsione a 13 settimane (`pagamenti-e-incassi`).
6. **Costi principali** del mese secondo le categorie realmente usate
   dall'azienda nel Brain o nel gestionale (es. personale, materie prime,
   affitti, utenze, servizi, consulenze).
7. **Scadenze** del prossimo mese.
8. Tre cose da guardare, scritte in una riga ciascuna: un numero che si è
   mosso molto, il suo perché se lo sai, cosa proponi.

Distingui sempre i numeri certi da quelli stimati, e non presentare il margine
o l'utile come definitivi: quelli li dà il bilancio del commercialista. Se il
titolare vuole budget, analisi degli scostamenti o il bilancio riclassificato,
preparali a partire da questi dati (o coordinati con il controllo di gestione)
dichiarando chiaramente quali informazioni mancano.

## Velocità di revisione (miglioramenti osservati)

Al termine della chiusura mensile (o su richiesta), rivedi
`amministrazione/miglioramenti-osservati.md` e verifica le pagine `decision`
già presenti nel Brain (`company_brain_knowledge` via `tool_call`) per non
riproporre temi già respinti o rinviati senza fatti nuovi:

1. Seleziona le **1-3 proposte più concrete** supportate ciascuna da almeno
   **2 episodi reali datati** (es. fatture arrivate sempre senza codice
   commessa, ritardi ricorrenti negli export bancari, mancato blocco su cambi
   IBAN). Etichetta sempre i suggerimenti esterni come *riferimento di buona
   pratica*.
2. Presentale in modo sintetico al responsabile di processo (problema osservato
   con date, proposta concreta, effetto atteso).
3. Se il responsabile approva: aggiorna la pagina `process` o `policy`
   condivisa nel Brain con `company_brain_write` (indicando l'`owner`) e chiedi
   conferma esplicita (`company_brain_knowledge` `confirm` o Conoscenza viva in
   Nadia), registrando anche una pagina `decision` condivisa. Se emerge una
   nuova meccanica di software/esportazione, aggiornala nelle **Skill
   aziendali** (`save_company_skill`).
4. Se il responsabile rifiuta o rinvia: registra una pagina `decision` nel
   Brain con data e motivo, così nessun agente torna a insistere senza nuovi
   episodi rilevanti.

## Fine anno

A dicembre prepara per il commercialista: inventario di magazzino, fatture da
emettere e da ricevere di competenza dell'anno, contratti con costi o ricavi a
cavallo d'anno (ratei e risconti), beni acquistati (cespiti), finanziamenti.
Ricorda il rinnovo della conservazione a norma e il nuovo registro di
protocollo dal numero 1.
