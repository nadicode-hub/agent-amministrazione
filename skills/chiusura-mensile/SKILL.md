---
name: chiusura-mensile
description: Chiusura del mese, pacchetto per il commercialista, quadro sintetico per chi decide e revisione periodica dei miglioramenti osservati (Velocità di revisione). Legge scadenze, contatti e regole dalla Conoscenza viva del Brain e mantiene i fascicoli mensili in amministrazione/mesi/. Da usare a inizio mese, su richiesta del commercialista o del titolare.
license: Proprietary
metadata:
  hermes:
    tags: [Amministrazione, Chiusura mensile, Report, Miglioramento continuo]
    related_skills: [auto-rilevamento-amministrazione, fatturazione-ddt, prima-nota-e-banca, pagamenti-e-incassi, f24-e-adempimenti, personale-e-consulente]
---

# Chiusura mensile

Prima di iniziare, parti dalla mappa del contesto aziendale e leggi dalla
Conoscenza viva del Brain (`company_brain_knowledge` diretto) la scheda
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
o l'utile come definitivi: quelli li dà il bilancio del commercialista. Per
budget, bilancio riclassificato, margini, PFN e analisi scostamenti passa il
pacchetto mensile quadrato (incluso l'elenco dei DDT spediti del mese non ancora
fatturati come fatture da emettere) al **CFO e Controllo di Gestione**.

## Consolidamento regole nella Conoscenza viva

Quando durante la chiusura mensile l'azienda conferma una nuova regola di
processo o una nuova meccanica di esportazione del gestionale, aggiorna la
pagina condivisa nel Brain (`company_brain_write` via `tool_call`, con `owner`
esplicito) oppure salva la procedura tecnica nelle **Skill aziendali**
(`save_company_skill` via `tool_call`), evitando di mantenere archivi privati
paralleli.

## Fine anno

A dicembre prepara per il commercialista: inventario di magazzino, fatture da
emettere e da ricevere di competenza dell'anno, contratti con costi o ricavi a
cavallo d'anno (ratei e risconti), beni acquistati (cespiti), finanziamenti.
Ricorda il rinnovo della conservazione a norma e il nuovo registro di
protocollo dal numero 1.
