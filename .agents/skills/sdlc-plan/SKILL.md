---
name: sdlc-plan
description: Legge intent.md e spec.md in docs/features/<feature-slug>/ e produce plan.md nella stessa cartella con i file da toccare, l'ordine dei task, i rischi e i test automatici di verifica, prima di scrivere codice. Da usare quando intento e spec sono approvati e l'utente vuole pianificare l'implementazione.
license: MIT
metadata:
  version: "0.3.0"
argument-hint: "[feature-slug o parte della spec da pianificare]"
---

# sdlc-plan

Produce `docs/features/<feature-slug>/plan.md`: un piano eseguibile, scritto **prima** di toccare il codice.

## Regole

- Non scrivere né modificare codice applicativo. L'unico file da scrivere è `docs/features/<feature-slug>/plan.md`.
- Nessuna implementazione senza approvazione esplicita dell'utente sul piano, nemmeno parziale o "di prova".
- Non dare per scontati linguaggio, framework o comandi: ricavali dal repository (README, file di build, script, test esistenti).
- Ogni file citato nel piano deve esistere nel repository oppure essere marcato come nuovo.
- Ogni requisito della spec (R…, N…) è coperto da almeno un task e da un test automatico, o da un controllo manuale motivato.
- Se esiste `docs/GLOSSARY.md`, task e test usano i suoi termini.

## Procedura

1. Individua la feature: se l'argomento è un `<feature-slug>`, usalo; se in `docs/features/` c'è una sola cartella, usa quella; se ce ne sono più, chiedi quale. Se trovi solo i vecchi `docs/intent.md` e `docs/spec.md`, proponi di spostarli in `docs/features/<feature-slug>/` e non spostarli senza conferma.
2. Leggi `docs/features/<feature-slug>/intent.md`. Se manca, fermati e suggerisci la skill `sdlc-intent`.
3. Leggi `docs/features/<feature-slug>/spec.md`. Se manca, fermati e suggerisci la skill `sdlc-spec`. Per i dettagli la spec ha la precedenza sull'intento.
4. Leggi `docs/GLOSSARY.md` se esiste.
5. Se la spec ha "Questioni aperte" che cambiano il piano, chiedile all'utente prima di proseguire.
6. Se `docs/features/<feature-slug>/plan.md` esiste già, chiedi se aggiornarlo o riscriverlo.
7. Esplora il repository: struttura, convenzioni, come si eseguono build e test, codice che si può riusare.
8. Se mancano informazioni che cambiano il piano, fai domande puntuali prima di scrivere.
9. Leggi `references/planning-checklist.md` e applicala.
10. Leggi `templates/plan-template.md` e scrivi `docs/features/<feature-slug>/plan.md` seguendolo.
11. Riassumi il piano all'utente e chiedi approvazione esplicita. Fermati qui: nessun codice finché l'utente non approva.
