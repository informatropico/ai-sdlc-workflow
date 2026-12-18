# Cross-Context Check

Procedura condivisa da `sdlc-discovery` (Passo 3), `sdlc-intent` e `sdlc-spec`. Leggi questo file solo quando la skill chiede di eseguire il controllo.

Obiettivo: far emergere, prima di scrivere codice, i punti in cui il contesto o la feature corrente si sovrappone ad altri contesti già esplorati nel progetto.

## Input

1. `docs/GLOSSARY.md`, se esiste.
2. Tutti i file `docs/discovery/*/03-context-canvas.md` **tranne** quello del contesto corrente.
3. L'oggetto da controllare: il canvas appena scritto (Discovery), la bozza di `intent.md` (Intent) o la bozza di `spec.md` (Spec).

Se non ci sono altri canvas, il controllo è concluso: dillo all'utente in una riga ("Nessun altro contesto da confrontare") e prosegui.

## Cosa cercare

Confronta l'oggetto con ogni altro canvas, in 4 categorie:

1. **Termini**: lo stesso termine con significato diverso, oppure lo stesso concetto con nomi diversi. Usa le voci del glossario e il campo "Contesto" per distinguerli.
2. **Attori**: persone, ruoli o sistemi esterni presenti in entrambi i contesti.
3. **Risorse condivise**: qualcosa di limitato che entrambi usano o modificano: persone, spazi, orari e calendari, quantità, budget, documenti.
4. **Assunzioni e responsabilità**: un'assunzione che contraddice quella di un altro canvas, oppure due contesti che prendono la stessa decisione o fanno rispettare la stessa regola.

## Classificazione

Per ogni sovrapposizione trovata:

- **Hotspot bloccante** quando c'è una contraddizione (cat. 4), una contesa su una risorsa (cat. 3: entrambi la modificano o la prenotano), oppure un termine con due significati usato in modo ambiguo (cat. 1).
  - Identificativo: `⚠ <PREFISSO>-HB<n>`, con il prefisso del contesto che lo scopre (`PASS-HB1`). In `sdlc-intent` e `sdlc-spec` si usa il prefisso del contesto di origine della feature; se la feature non viene da una Discovery, `HB<n>`, locale alla feature.
  - Formato: `⚠ PASS-HB1 (con LEZ): <domanda da chiarire>`.
- **Relazione** in tutti gli altri casi: un attore in comune, una risorsa solo letta, un evento scambiato.
  - Formato: `<contesto> (<PREFISSO>): <cosa si condivide o si scambia, e in che direzione>`.

Nel dubbio, classifica come Hotspot bloccante: costa una domanda, evita un conflitto nel codice.

## Risoluzione

1. **Fermati** ed elenca all'utente tutti gli Hotspot bloccanti, uno per riga, con il contesto coinvolto.
2. Chiariscili uno alla volta. Un Hotspot bloccante si chiude solo con una **decisione esplicita dell'utente**, per esempio quale contesto decide, quale termine si usa, come si divide la risorsa.
3. Registra la decisione:
   - nel canvas del contesto corrente, sezione "Hotspot bloccanti";
   - nel canvas dell'altro contesto, stessa sezione, **solo dopo conferma esplicita** dell'utente a modificarlo;
   - in `docs/GLOSSARY.md`, se la decisione riguarda un termine.
4. Le Relazioni non bloccano: annotale e prosegui.
5. Se una decisione non si può prendere ora, l'Hotspot resta aperto e la skill non procede oltre il punto indicato nella sua procedura.

## Esito da riportare

Alla fine, riassumi all'utente: Hotspot bloccanti trovati e come sono stati risolti, Relazioni annotate, canvas e voci di glossario modificati.
