---
name: sdlc-intent
description: Scrive docs/features/<feature-slug>/intent.md, che descrive cosa costruire e perché, senza dettagli tecnici. Se esiste una Domain Discovery (docs/discovery/, docs/GLOSSARY.md) promuove una slice della story map a feature; altrimenti fa un'intervista breve e taglia la richiesta in una fetta verticale piccola. Da usare all'inizio di una nuova funzionalità, dopo sdlc-discovery, o quando l'utente chiede di definire o chiarire l'intento.
license: MIT
metadata:
  version: "0.4.0"
argument-hint: "[descrizione breve dell'idea o slice da promuovere]"
---

# sdlc-intent

Produce `docs/features/<feature-slug>/intent.md` nel progetto corrente: il **cosa** e il **perché**, mai il **come**.

## Regole

- Nessun dettaglio tecnico: niente linguaggi, framework, librerie, architettura, nomi di file.
- Se l'utente risponde in termini tecnici, riporta la risposta al bisogno che c'è dietro ("che problema risolve per chi la usa?").
- Una domanda alla volta. Al massimo 6 domande in tutto, oltre al controllo di Story Splitting.
- Un `intent.md` descrive una sola fetta verticale: piccola, con un solo obiettivo, utile da sola a chi la usa.
- Se esiste `docs/GLOSSARY.md`, ogni termine di dominio nell'intento è un termine del glossario.
- Le storie della story map si citano sempre con l'identificativo completo, prefisso incluso (`PASS-S1.1`).
- Non inventare risposte. Se un punto resta aperto, scrivilo in "Questioni aperte".

## Procedura

### 1. Preparazione
1. Controlla se esistono `docs/discovery/` e `docs/GLOSSARY.md`.
2. Se esistono i vecchi `docs/intent.md`, `docs/spec.md` o `docs/plan.md` (versioni precedenti del metodo), proponi all'utente di spostarli in `docs/features/<feature-slug>/`. Non spostarli senza conferma.
3. Se l'utente indica una feature già presente in `docs/features/`, leggi il suo `intent.md` e chiedi se aggiornarlo o ricominciare da capo.

### 2a. Con Discovery (`docs/discovery/` esiste)
1. Se ci sono più contesti in `docs/discovery/`, chiedi quale usare.
2. Leggi `04-story-map.md`, `03-context-canvas.md` e `docs/GLOSSARY.md`. Leggi `01-domain-story.md` e `02-event-storming.md` solo se servono per chiarire una storia.
3. Se la story map non è `validato`, avvisa l'utente e suggerisci di completare `sdlc-discovery` prima di proseguire. Se le sue storie non hanno il prefisso di contesto (versioni precedenti del metodo), proponi di aggiungerlo a tutti gli identificativi della story map e delle feature già promosse; non farlo senza conferma.
4. Chiedi quale slice, o quali storie (`PASS-S1.1`, `PASS-S1.2`…), promuovere a feature. Proponi la prima slice non ancora promossa (vedi "Promozione a feature" nella story map).
5. Ricava problema, risultato, utenti, vincoli e fuori ambito dagli artefatti. Fai domande solo su ciò che manca. Lo Story Splitting non serve: la fetta è già tagliata dalla story map.
6. Le storie delle altre slice vanno in "Fette successive (candidate)", con il loro identificativo completo; gli Hotspot aperti e le assunzioni del canvas che riguardano la slice vanno in "Questioni aperte".
7. Vai al passo 3.

### 2b. Senza Discovery
1. Se l'utente ha passato una descrizione come argomento, usala come punto di partenza e salta le domande a cui risponde già.
2. Chiedi quale problema vuole risolvere (o usa l'argomento).
3. **Story Splitting**, prima di continuare. La richiesta è troppo ampia se mescola più obiettivi, serve tipi di utenti diversi in modi diversi, contiene molti "e anche…", o non si riesce a descrivere il risultato in una frase.
   - Se è troppo ampia, leggi la sezione "Story Splitting" di `references/interview-guide.md`, proponi 2–3 fette verticali (ognuna utile da sola, non un pezzo tecnico come "prima il database") e chiedi quale fare per prima.
   - Le fette escluse non si perdono: annotale per "Fette successive (candidate)", una riga ciascuna.
   - Se è già piccola, prosegui senza dirlo.
   - Se le fette sono molte o il dominio è poco chiaro, suggerisci `sdlc-discovery`.
4. Intervista sulla fetta scelta, in quest'ordine, saltando ciò che è già chiaro:
   1. Per chi? Quali persone o sistemi sono coinvolti?
   2. Che cosa cambia per loro quando è fatto?
   3. Come capiremo che ha funzionato? (criteri di successo osservabili)
   4. Che cosa è esplicitamente fuori ambito?
   5. Ci sono vincoli non tecnici? (tempi, budget, normative, persone coinvolte)
5. Se le risposte sono vaghe o tecniche, leggi `references/interview-guide.md` per le domande di approfondimento.

### 3. Glossario
Se esiste `docs/GLOSSARY.md`, controlla i termini di dominio della bozza:
- un sinonimo da evitare si sostituisce con il termine del glossario;
- un termine nuovo si propone all'utente con una definizione e, se confermato, si aggiunge a `docs/GLOSSARY.md` seguendo `../sdlc-discovery/templates/glossary.md`.

Senza glossario, salta questo passo.

### 4. Cross-Context Check
Se esistono canvas in `docs/discovery/*/03-context-canvas.md` (con o senza Discovery per questa feature), leggi `../sdlc-discovery/references/cross-context-check.md` ed eseguilo sulla bozza dell'intento, escludendo il canvas del contesto di origine. Cerca in particolare se la fetta aggiunge attività su attori, risorse o termini già usati da altri contesti (per esempio gli stessi orari, spazi o persone).
- Le Relazioni vanno in "Impatti su altri contesti".
- Gli Hotspot bloccanti vanno risolti con l'utente prima di scrivere `intent.md`. Se la decisione richiede di ripensare un contesto, suggerisci di tornare a `sdlc-discovery` e fermati.

Senza canvas, salta questo passo.

### 5. Scrittura
1. Riformula l'intento in 3–5 righe e chiedi conferma.
2. Proponi `<feature-slug>` (minuscole, parole separate da trattini, senza accenti) e chiedi conferma.
3. Leggi `templates/intent-template.md` e scrivi `docs/features/<feature-slug>/intent.md` seguendolo. Crea le cartelle se mancano.
   - "Origine" dice da dove viene la fetta: contesto e storie della story map con l'identificativo completo (`PASS-S1.1`), oppure "Intervista diretta".
   - "Impatti su altri contesti" riporta l'esito del Cross-Context Check.
   - "Questioni aperte" raccoglie i dubbi su questa fetta: li riprende `sdlc-spec`.
   - "Fette successive (candidate)", dentro "Fuori ambito", raccoglie il lavoro rimandato.
4. Con Discovery, aggiorna "Promozione a feature" in `04-story-map.md` con gli identificativi completi delle storie promosse e il percorso della feature (`PASS-S1.1, PASS-S1.2 → docs/features/<feature-slug>/`).
5. Suggerisci come passo successivo la skill `sdlc-spec`.
