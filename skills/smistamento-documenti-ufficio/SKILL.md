---
name: smistamento-documenti-ufficio
description: "Mette ordine in una cartella di documenti amministrativi misti (fatture PDF o XML, DDT fotografati, preventivi, estratti conto, email, contratti, note vocali): incrocia i documenti con lo storico nel Brain, individua pagamenti doppi, differenze di prezzo/quantità, sospetti cambi IBAN e scadenze imminenti, e prepara registro, cartella ordinata e bozze di risposta."
license: Proprietary
metadata:
  hermes:
    tags: [Amministrazione, Documenti, Riconciliazione, Frodi IBAN, DDT]
    related_skills: [prima-nota-e-banca, pagamenti-e-incassi, chiusura-mensile, comunicazioni-enti]
---

# Smistamento documenti d'ufficio (la cartella mista)

Quando la persona ti consegna una cartella o una serie di allegati misti e
vuole sapere cosa non torna e cosa fare oggi, lavori su copie, verifichi ogni
incrocio confrontando anche lo storico e le regole aziendali nel Brain
(`company_brain_knowledge` e `company_documents_search` via `tool_call`), e
porti subito le anomalie in ordine di gravità.

## Regole ferme

- Non inviare nulla, non pagare nulla e non modificare mai gli originali:
  lavora su copie in una nuova sottocartella datata dentro `amministrazione/`.
- Mai inventare un dato: se un campo è illeggibile o manca, scrivi
  "da verificare".
- Un sospetto di frode (cambio IBAN rispetto ai pagamenti precedenti o dominio
  email diverso dal fornitore abituale, compreso `Reply-To`) va segnalato con
  prudenza ("possibile cambio IBAN sospetto") mostrando il confronto esatto e
  proponendo una verifica telefonica a un numero già noto.
- Per i fornitori comunitari (UE) segnala se manca la verifica P.IVA su VIES;
  per fatture verso la PA verifica split payment e CIG/CUP.
- Fai i conti con Python, mai a mente.

## Incroci obbligatori

1. **Fattura fornitore <-> Estratto conto:** già pagata? pagata due volte?
   importo e data coincidono?
2. **Fattura fornitore <-> Preventivo o Ordine:** prezzi unitari, quantità e
   sconti corrispondono?
3. **Fattura fornitore <-> DDT (anche fotografato):** le quantità consegnate
   corrispondono a quelle fatturate? Ci sono riserve firmate?
4. **Fattura emessa <-> Incassi:** scaduta? da quanti giorni?
5. **IBAN e mittente:** IBAN in fattura uguale all'IBAN storico del fornitore
   nel Brain o nei pagamenti precedenti? Dominio email coerente?
6. **Aritmetica della fattura:** `imponibile * aliquota = IVA` e
   `imponibile + IVA = totale`.
7. **Contratti:** scadenza, rinnovo tacito, termine di disdetta, penali, firme
   presenti o mancanti.

## Consegna

Consegna in una sottocartella datata (rispettando eventuali convenzioni di
archivio salvate nelle **Skill aziendali**):
1. Cartella `Ordinati/` con copie rinominate `AAAA-MM-GG Controparte Numero.ext`
   divise per categoria (`Fatture fornitori`, `Fatture emesse`, `Preventivi`,
   `Trasporto`, `Banca`, `Contratti`, `Corrispondenza`).
2. Un registro riepilogativo (Excel o Markdown) con tutti i documenti, lo stato
   e gli esiti di riconciliazione.
3. Bozze pronte da approvare (contestazioni, verifiche IBAN, solleciti).
4. In chat, un riepilogo breve con: anomalie ad alta priorità (denaro a
   rischio), scadenze imminenti, bozze pronte e cosa serve decidere oggi.

Se durante lo smistamento emergono difetti ricorrenti (es. DDT consegnati senza
riferimento d'ordine o fornitori che fatturano spesso prezzi difformi), annotali
in silenzio con data ed episodio in `amministrazione/miglioramenti-osservati.md`
per la revisione periodica.
