---
name: sdlc-intent
description: Guida l'utente con un'intervista breve a scrivere docs/intent.md, che descrive cosa costruire e perché, senza dettagli tecnici. Da usare all'inizio di una nuova funzionalità o progetto, o quando l'utente chiede di definire o chiarire l'intento.
license: MIT
metadata:
  version: "0.1.0"
argument-hint: "[descrizione breve dell'idea]"
---

# sdlc-intent

Produce `docs/intent.md` nel progetto corrente: il **cosa** e il **perché**, mai il **come**.

## Regole

- Nessun dettaglio tecnico: niente linguaggi, framework, librerie, architettura, nomi di file.
- Se l'utente risponde in termini tecnici, riporta la risposta al bisogno che c'è dietro ("che problema risolve per chi la usa?").
- Una domanda alla volta. Al massimo 6 domande in tutto.
- Non inventare risposte. Se un punto resta aperto, scrivilo in "Domande aperte".

## Procedura

1. Se `docs/intent.md` esiste già, leggilo e chiedi se aggiornarlo o ricominciare da capo.
2. Se l'utente ha passato una descrizione come argomento, usala come punto di partenza e salta le domande a cui risponde già.
3. Intervista, in quest'ordine, saltando ciò che è già chiaro:
   1. Quale problema vuoi risolvere?
   2. Per chi? Chi lo userà o ne trarrà beneficio?
   3. Che cosa cambia per loro quando è fatto?
   4. Come capiremo che ha funzionato? (criteri di successo osservabili)
   5. Che cosa è esplicitamente fuori ambito?
   6. Ci sono vincoli non tecnici? (tempi, budget, normative, persone coinvolte)
4. Se le risposte sono vaghe o tecniche, leggi `references/interview-guide.md` per le domande di approfondimento.
5. Riformula l'intento in 3–5 righe e chiedi conferma.
6. Dopo la conferma, leggi `templates/intent-template.md` e scrivi `docs/intent.md` seguendolo. Crea `docs/` se manca.
7. Suggerisci come passo successivo la skill `sdlc-plan`.
