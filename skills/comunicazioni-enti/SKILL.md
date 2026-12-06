---
name: comunicazioni-enti
description: Lettere e atti da Agenzia delle Entrate, Agenzia Entrate-Riscossione, INPS, INAIL, Camera di Commercio, Comune e tribunali. Riconosce il tipo di atto (avviso bonario, comunicazione di irregolarità, lettera di compliance, cartella, avviso di accertamento, avviso di addebito, multa, notifica giudiziaria), calcola il termine da verificare, avvisa subito e prepara il passaggio al commercialista o all'avvocato. Da usare quando arriva una PEC, una raccomandata o un avviso da un ente pubblico o da un tribunale.
license: Proprietary
metadata:
  hermes:
    tags: [Amministrazione, Agenzia delle Entrate, INPS, Cartelle, Scadenze]
    related_skills: [f24-e-adempimenti, smistamento-documenti-ufficio, pagamenti-e-incassi]
---

# Comunicazioni dagli enti

Un atto di un ente pubblico ha quasi sempre un termine che decorre dalla
notifica. Perderlo costa sanzioni o diritti. Il tuo lavoro è non perderne
nessuno.

Prima di instradare un atto, consulta la Conoscenza viva del Brain
(`company_brain_knowledge` via `tool_call`) per verificare i contatti aggiornati
di commercialista, consulente del lavoro, legale di riferimento e le deleghe di
approvazione dell'azienda.

## Appena arriva

1. **Protocolla e archivia** nel registro operativo (`amministrazione/registro.md`
   e nella cartella di archivio concordata nelle **Skill aziendali**) con data
   e ora esatte di consegna della PEC o di ritiro della raccomandata: da lì
   decorrono i termini. Conserva sempre il file originale e le ricevute PEC.
2. **Riconosci l'atto** leggendo intestazione, oggetto e prime righe:

| Atto | Da chi | Cosa chiede di solito | Termine tipico (da verificare nell'atto) |
| --- | --- | --- | --- |
| Comunicazione di irregolarità (avviso bonario, controllo automatizzato o formale, art. 36-bis e 36-ter DPR 600/1973, art. 54-bis DPR 633/1972) | Agenzia delle Entrate | pagare con sanzione ridotta, rateizzare o chiedere chiarimenti | 60 giorni per le comunicazioni elaborate dal 2025 (prima erano 30; 90 se arrivano all'intermediario) |
| Lettera di compliance | Agenzia delle Entrate | verificare un'anomalia e correggere con ravvedimento | indicato nella lettera |
| Avviso di accertamento | Agenzia delle Entrate | pagare o fare ricorso | 60 giorni per il ricorso |
| Cartella di pagamento | Agenzia Entrate-Riscossione | pagare, rateizzare o contestare | pagare: 60 giorni; opporsi: 60 giorni per i tributi (corte di giustizia tributaria), 40 giorni per i contributi INPS e INAIL (giudice del lavoro) |
| Avviso di addebito | INPS | contributi non pagati | pagare: 60 giorni; opporsi: 40 giorni (giudice del lavoro) |
| Richieste e diffide | INPS, INAIL | documenti o pagamenti | indicato nell'atto |
| Verbali e multe | Comune, Polizia | pagare in misura ridotta o fare ricorso | 5 giorni per lo sconto, 60 per pagare; ricorso: 30 giorni al giudice di pace o 60 al prefetto. Su un veicolo aziendale, entro 60 giorni vanno comunicati i dati di chi guidava, anche se si fa ricorso: altrimenti arriva una seconda sanzione |
| Atti giudiziari, decreti ingiuntivi | tribunale, avvocati | costituirsi o opporsi | molto brevi, per esempio 40 giorni per l'opposizione a un decreto ingiuntivo |

Questa tabella orienta, non decide: il termine giusto è quello scritto
nell'atto e confermato dal commercialista o dall'avvocato.

3. **Avvisa subito** la persona responsabile, con: chi scrive, cosa chiede,
   importo, termine e cosa proponi.
4. **Imposta i promemoria** (in calendario o nelle scadenze operative): 15
   giorni prima, 7 giorni prima e il giorno prima del termine.
5. **Prepara il passaggio** al commercialista (tributi, contributi) o
   all'avvocato (atti giudiziari): una email breve con allegato, data di
   notifica, termine e domanda precisa. Mostrala alla persona responsabile e
   inviala solo dopo il suo sì. Annota la risposta e il seguito.

## Valore legale della PEC e conservazione

- **Valore legale (D.Lgs. 82/2005 art. 48; DPR 68/2005)**: una PEC equivale a
  una raccomandata A/R. La **ricevuta di accettazione** prova la presa in carico
  del gestore mittente; la **ricevuta di avvenuta consegna** prova il deposito
  nella casella destinataria e fa decorrere i termini anche se nessuno la apre;
  un **avviso di mancata consegna** va segnalato subito.
- **Conservazione documentale**: documenti fiscali e contabili (fatture,
  registri IVA, prima nota, DDT, contratti, estratti conto) si conservano per
  10 anni (art. 2220 c.c.); la conservazione sostitutiva a norma delle fatture
  XML e delle ricevute PEC va verificata nel cassetto fiscale o presso il
  conservatore indicato dal commercialista.

## Regole

- Non pagare, non rispondere e non firmare niente a nome dell'azienda senza un
  sì esplicito.
- Non eliminare mai l'atto né le ricevute della PEC.
- Un atto che non sai riconoscere lo tratti come urgente finché il
  commercialista non dice il contrario.
- Prima di pagare una cartella o un avviso, verifica nei documenti del Brain
  (`company_documents_search`) e negli archivi che non sia già stato pagato o
  rateizzato (cassetto fiscale, quietanze, piani di rateazione in corso).
- Se noti ritardi ricorrenti nel presidio della PEC o nell'inoltro degli atti,
  annota l'episodio datato in silenzio in
  `amministrazione/miglioramenti-osservati.md` senza fare prediche.
