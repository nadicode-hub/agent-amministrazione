---
name: fatturazione-ddt
description: "Controllo dei DDT emessi non ancora fatturati rispetto a evasioni parziali, resi, note di credito e condizioni di fatturazione in anagrafica cliente, preparazione di lotti di fatturazione immediata o differita (TD24 entro il 15 del mese successivo) e gestione dei permessi ERP in sola lettura."
license: Proprietary
metadata:
  hermes:
    tags: [DDT, Fatturazione, Ciclo Attivo, TD24, Business Central, Anagrafica]
    related_skills: [auto-rilevamento-amministrazione, f24-e-adempimenti, pagamenti-e-incassi, chiusura-mensile]
---

# Fatturazione clienti da DDT emessi e condizioni in anagrafica

Trasformare con puntualità i DDT spediti in fatture corrette riduce i ritardi di incasso, evita errori di fine mese sulle fatture differite (`TD24`) e garantisce al CFO ricavi di competenza puliti.

Prima di estrarre i DDT, leggi dalla Conoscenza viva (`company_brain_knowledge` diretto) eventuali regole aziendali di raggruppamento mensile, spese di trasporto/imballo, sconti e fidi cliente, e verifica se esistono **Skill aziendali** sul gestionale in uso.

## Procedura operativa rigorosa (zero scorciatoie)

1. **Estrai i DDT spediti nel periodo e verifica ciò che è davvero ancora fatturabile:**
   - **Business Central:** leggi testate (`SALESSHIPMENTS_PAG30062`) e righe (`SALESSHIPMENTLINES_PAG30063`) e incrocia i movimenti effettivamente fatturati (`ITEMLEDGERENTRIES_PAG30069` con `salesAmountActual != 0`, `SALESINVOICES_PAG30012` e righe fattura, note di credito/resi).
   - **Database SQL / altri ERP / esportazioni CSV:** controlla sempre i campi nativi di quantità spedita, quantità già fatturata, quantità resa/stornata e stato ordine/DDT.
   - **Regola di sicurezza:** non assumere MAI che "manca il numero fattura sulla testata = tutto il DDT è da fatturare al prezzo di listino". Verifica sempre:
     - **evasioni e fatturazioni parziali** (fattura solo la quantità residua non fatturata);
     - **resi merce o rettifiche** collegati al DDT;
     - **omaggi / campioni / conto visione / conto lavorazione** (causale trasporto diversa dalla vendita -> NON vanno fatturati come vendita ordinaria!).
2. **Incrocia le condizioni di fatturazione e pagamento in anagrafica cliente:**
   - Recupera per ogni cliente `paymentTermsCode` / termini di pagamento (`30GGFM`, `60GGFM`, `RI.BA.`, bonifico a vista, anticipato, avviso merce pronta), modalità di raggruppamento (fattura immediata per singolo DDT vs **fattura differita riepilogativa fine mese `TD24`**), esenzioni IVA / dichiarazioni d'intento attive (verifica plafond residuo!), sconti di testata, spese trasporto/imballo e stato fido/blocco cliente.
   - Valorizza l'imponibile stimato della sola quantità residua fatturabile applicando sconti di riga e testata; se `unitPrice` è `0` o mancante (fuori da causale omaggio/campione verificata), segnalalo esplicitamente come **Prezzo da verificare** (mai stimarlo o inventarlo).
3. **Classifica per priorità operativa e prepara il lotto di approvazione:**
   - **Urgenze normative (`TD24`):** DDT del mese precedente ancora aperti in prossimità del termine di emissione della fattura differita (verifica sempre la scadenza del giorno 15 e i festivi con `public-holidays` e `f24-e-adempimenti`).
   - **DDT a fatturazione immediata / a vista / avviso merce pronta:** pronti per emissione subito.
   - **DDT fermi oltre 30 giorni dalla spedizione:** da sbloccare con commerciale o logistica.
   - **Anomalie bloccanti:** prezzo zero non giustificato, causale trasporto incerta, condizioni pagamento mancanti, dichiarazione d'intento scaduta o plafond quasi esaurito, cliente bloccato o con scaduto elevato.
4. **Approvazione esplicita e permessi ERP:**
   - Non emetti mai fatture definitive né invii file allo SDI senza un sì esplicito della persona responsabile.
   - Se il connettore ERP è in **sola lettura** (es. Business Central con soli strumenti `LIST_*`), consegna il prospetto del lotto pronto per la fatturazione (raggruppato per cliente e condizione, con riferimenti esatti DDT, date e imponibili) pronto da inserire o importare nel gestionale, e indica chiaramente che la creazione automatica di bozze in ERP richiede l'abilitazione in scrittura da parte del partner IT.
   - Condividi con il **CFO** il totale dei DDT spediti di competenza non ancora fatturati a fine mese (`fatture da emettere`), così la chiusura gestionale riflette la competenza reale.
