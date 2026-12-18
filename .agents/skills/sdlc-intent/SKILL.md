---
name: sdlc-intent
description: Guida l'utente con un'intervista breve a scrivere docs/intent.md, che descrive cosa costruire e perché, senza dettagli tecnici. Se la richiesta è troppo ampia la taglia prima in una fetta verticale piccola. Da usare all'inizio di una nuova funzionalità o progetto, o quando l'utente chiede di definire o chiarire l'intento.
license: MIT
metadata:
  version: "0.2.0"
argument-hint: "[descrizione breve dell'idea]"
---

# sdlc-intent

Produce `docs/intent.md` nel progetto corrente: il **cosa** e il **perché**, mai il **come**.

## Regole

- Nessun dettaglio tecnico: niente linguaggi, framework, librerie, architettura, nomi di file.
- Se l'utente risponde in termini tecnici, riporta la risposta al bisogno che c'è dietro ("che problema risolve per chi la usa?").
- Una domanda alla volta. Al massimo 6 domande in tutto, oltre al controllo di Story Splitting.
- Un `intent.md` descrive una sola fetta verticale: piccola, con un solo obiettivo, utile da sola a chi la usa.
- Non inventare risposte. Se un punto resta aperto, scrivilo in "Questioni aperte".

## Procedura

1. Se `docs/intent.md` esiste già, leggilo e chiedi se aggiornarlo o ricominciare da capo.
2. Se l'utente ha passato una descrizione come argomento, usala come punto di partenza e salta le domande a cui risponde già.
3. Chiedi quale problema vuole risolvere (o usa l'argomento).
4. **Story Splitting**, prima di continuare. La richiesta è troppo ampia se mescola più obiettivi, serve tipi di utenti diversi in modi diversi, contiene molti "e anche…", o non si riesce a descrivere il risultato in una frase.
   - Se è troppo ampia, leggi la sezione "Story Splitting" di `references/interview-guide.md`, proponi 2–3 fette verticali (ognuna utile da sola, non un pezzo tecnico come "prima il database") e chiedi quale fare per prima.
   - Le fette escluse non si perdono: annotale per "Fette successive (candidate)", una riga ciascuna.
   - Se è già piccola, prosegui senza dirlo.
5. Intervista sulla fetta scelta, in quest'ordine, saltando ciò che è già chiaro:
   1. Per chi? Quali persone o sistemi sono coinvolti?
   2. Che cosa cambia per loro quando è fatto?
   3. Come capiremo che ha funzionato? (criteri di successo osservabili)
   4. Che cosa è esplicitamente fuori ambito?
   5. Ci sono vincoli non tecnici? (tempi, budget, normative, persone coinvolte)
6. Se le risposte sono vaghe o tecniche, leggi `references/interview-guide.md` per le domande di approfondimento.
7. Riformula l'intento in 3–5 righe e chiedi conferma.
8. Dopo la conferma, leggi `templates/intent-template.md` e scrivi `docs/intent.md` seguendolo. Crea `docs/` se manca.
   - "Questioni aperte" raccoglie i dubbi su questa fetta: li riprende `sdlc-spec`.
   - "Fette successive (candidate)", dentro "Fuori ambito", raccoglie il lavoro rimandato: ognuna può diventare un nuovo giro di `sdlc-intent`.
9. Suggerisci come passo successivo la skill `sdlc-spec`.
