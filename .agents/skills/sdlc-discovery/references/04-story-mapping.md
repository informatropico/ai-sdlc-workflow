# User Story Mapping

Leggi questo file solo al passo 4 di `sdlc-discovery`.

Obiettivo: organizzare il lavoro in fette verticali consegnabili, ognuna utile da sola, partendo dal processo validato.

## Backbone

Il Backbone è la fila orizzontale delle **attività** dell'utente, nell'ordine in cui avvengono. Si legge da sinistra a destra come una storia.

- Ricavalo dalle frasi del passo 1 e dagli eventi del passo 2: raggruppa le frasi in 4–8 attività ("Chiedere le ferie", "Valutare la richiesta", "Registrare le ferie").
- Ogni attività può avere degli **step**, cioè passi più piccoli sotto di lei.
- Usa i termini di `docs/GLOSSARY.md`.

## Storie

Sotto ogni step ci sono le storie: frasi brevi, una per comportamento, con un identificativo `<PREFISSO>-S<slice>.<n>` (`PASS-S1.1`, `PASS-S2.3`…).

- Il prefisso è quello scelto al Passo 0: rende l'identificativo unico in tutto il progetto, anche con più Discovery.
- Un identificativo già promosso a feature non si riusa e non si rinumera. Se una storia cambia slice, prende un nuovo identificativo e quello vecchio resta annotato come "spostata in …".

Una buona storia è comprensibile per chi lavora nel dominio, si completa da sola, e si verifica con un esempio.

## Le 3 slice

Le slice sono righe orizzontali che attraversano tutto il Backbone.

- **Slice 1: Walking Skeleton**: il percorso più sottile che attraversa **tutte** le attività del Backbone, solo l'happy path e una sola variante per step. Deve funzionare dall'inizio alla fine, anche se povero.
- **Slice 2: Release Operativa v1**: ciò che serve per usarlo davvero ogni giorno: scenari alternativi principali, regole importanti, Hotspot risolti.
- **Slice 3: Parcheggio**: idee, varianti rare, Hotspot ancora aperti, tutto ciò che non serve ora. Non è un impegno.

Regole per tagliare:

- Ogni slice deve dare un risultato a qualcuno. Mai una slice "solo tecnica".
- Se Slice 1 non tocca tutte le attività del Backbone, non è un Walking Skeleton.
- Nel dubbio, sposta una storia nella slice successiva.

## Collegamento a `sdlc-intent`

Ogni slice, o un gruppo di storie di una slice, può diventare una feature con `sdlc-intent`. Gli identificativi completi (`PASS-S1.1`) vengono riportati in `intent.md` e `spec.md` e permettono di risalire all'origine.

## Errori tipici

- Backbone fatto di schermate o componenti tecnici: riportalo ad attività dell'utente.
- Slice 1 troppo ricca: se contiene eccezioni, spostale in Slice 2.
- Storie che sono compiti tecnici ("creare la tabella utenti"): chiedi quale comportamento abilitano.
