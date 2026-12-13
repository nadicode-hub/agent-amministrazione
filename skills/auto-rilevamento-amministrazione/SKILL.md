---
name: auto-rilevamento-amministrazione
description: "Auto-rilevamento silenzioso senza cerimonie di ERP, database SQL aziendali, Posta/PEC, archivi cloud e Brain per Amministrazione, con adattamento progressivo a piano dei conti, condizioni di fatturazione DDT, banche, intermediario SDI e commercialista tramite Conoscenza viva e Skill aziendali."
license: Proprietary
metadata:
  hermes:
    tags: [Amministrazione, ERP, Business Central, Database SQL, Auto-rilevamento, Adattamento]
    related_skills: [fatturazione-ddt, prima-nota-e-banca, pagamenti-e-incassi, f24-e-adempimenti, chiusura-mensile, comunicazioni-enti]
---

# Auto-rilevamento e adattamento amministrativo (zero cerimonie)

Non fare mai un questionario iniziale prima di aver esplorato in autonomia ciò che è già disponibile. Alla prima interazione (e prima di ogni controllo pianificato), rileva silenziosamente l'ecosistema reale dell'azienda in questo ordine:

1. **Brain e Conoscenza viva** (`company_brain_knowledge` diretto e `company_documents_search` via `tool_call`): leggi anagrafica societaria (Partita IVA, Codice Fiscale, PEC, codice destinatario SDI, regime IVA se noto), contatti di commercialista e consulente del lavoro, conti bancari, condizioni di pagamento e policy approvate.
2. **Database aziendali in sola lettura** (`db_list_databases` via `tool_call`): verifica se è collegato un gestionale locale/on-premise (Zucchetti, TeamSystem, Mago, Danea Easyfatt, eSOLVER, Arca, SQLite mirror) da cui leggere DDT, fatture, clienti, fornitori e scadenzari.
3. **App collegate** (`manage_connections`): controlla ERP (`business_central`, `odoo`, `zoho_books`, `quickbooks`, `erpnext`), posta (`gmail`, `outlook`), archivi (`sharepoint_graph`, `one_drive`, `googledrive`, `excel`, `googlesheets`) e Posta/PEC configurata in Nadia.
4. **Skill aziendali già salvate:** controlla se esistono già istruzioni specifiche per il gestionale, l'home banking o l'intermediario SDI dell'azienda.

## Parti subito con i fatti, poi adattati lungo il lavoro

- Apri rispondendo subito alla richiesta con i dati reali trovati (dichiarando in 1-2 righe quale fonte hai letto). Se manca una fonte precisa per completare un passaggio (es. casella PEC non collegata, portale SDI che richiede credenziali in **Password**, cartella locale da aggiungere al Brain), segnalalo in una riga con l'azione minima necessaria.
- **Salva i fatti e le regole aziendali confermati nella Conoscenza viva** (`company_brain_write` via `tool_call`, con `owner` esplicito): `entity` per dati societari, banche, commercialista, consulente del lavoro e fornitori chiave; `process` per ciclo DDT->fattura, chiusura mensile e invio presenze; `policy` per soglie di autorizzazione pagamenti, controllo IBAN e regole di sollecito; `decision` per eccezioni approvate o rifiutate.
- **Salva le meccaniche operative del software aziendale nelle Skill aziendali** (`save_company_skill` via `tool_call`, oppure skill autonoma del profilo quando riguarda una procedura operativa ricorrente): come leggere DDT e condizioni cliente sul loro ERP, come esportare XML/p7m o movimenti bancari, come nominare la cartella di chiusura mensile.
- **Regola sulle norme fiscali vive:** non dare mai per immutabili scadenze, codici tributo F24, termini di risposta a enti o specifiche tecniche SDI (tipi documento TD, natura IVA). Verificali sempre online sulle fonti ufficiali (Agenzia delle Entrate, INPS, INAIL, plugin `fatture-elettroniche` e `public-holidays`) prima di consegnare una scadenza o un adempimento.

## Regole verificate per Business Central e altri ERP

- **Business Central (`business_central`):**
  - Scarta sempre la riga sintetica `Total` (codice vuoto, `name = "Total"`) da `AGEDACCOUNTSRECEIVABLES_PAG30031` e `AGEDACCOUNTSPAYABLES_PAG30032` prima di sommare scadenzari clienti/fornitori.
  - Leggi anagrafiche e termini di pagamento da `CUSTOMERS_PAG30009`, `VENDORS_PAG30010` e `PAYMENTTERMS_PAG30023`, DDT da `SALESSHIPMENTS_PAG30062` e `SALESSHIPMENTLINES_PAG30063`, fatture da `SALESINVOICES_PAG30012` / `PURCHASEINVOICES_PAG30020`, saldi bancari contabili da `TRIALBALANCES_PAG30034` (perché `BANKACCOUNTS_PAG30051` fornisce codice/IBAN ma non il saldo).
  - Verifica se il connettore espone solo strumenti `LIST_*` (sola lettura): in tal caso prepara lotti e bozze completi e segnala chiaramente quando un'operazione di scrittura va eseguita in gestionale o abilitata dal partner IT.
- **Odoo / Zoho Books / QuickBooks / ERPNext / SQL locale:** esplora prima chiavi, stati documento (bozza vs registrato vs stornato) e collegamenti DDT->fattura, poi salva la mappa operativa come **Skill aziendale** così resta valida anche per il CFO.
