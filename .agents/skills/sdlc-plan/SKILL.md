---
name: sdlc-plan
description: Legge docs/intent.md e docs/spec.md e produce docs/plan.md con i file da toccare, l'ordine dei task, i rischi e i test automatici di verifica, prima di scrivere codice. Da usare quando intento e spec sono approvati e l'utente vuole pianificare l'implementazione.
license: MIT
metadata:
  version: "0.2.0"
argument-hint: "[parte della spec da pianificare]"
---

# sdlc-plan

Produce `docs/plan.md`: un piano eseguibile, scritto **prima** di toccare il codice.

## Regole

- Non scrivere né modificare codice applicativo. L'unico file da scrivere è `docs/plan.md`.
- Nessuna implementazione senza approvazione esplicita dell'utente sul piano, nemmeno parziale o "di prova".
- Non dare per scontati linguaggio, framework o comandi: ricavali dal repository (README, file di build, script, test esistenti).
- Ogni file citato nel piano deve esistere nel repository oppure essere marcato come nuovo.
- Ogni requisito della spec (R…, N…) è coperto da almeno un task e da un test automatico, o da un controllo manuale motivato.

## Procedura

1. Leggi `docs/intent.md`. Se manca, fermati e suggerisci la skill `sdlc-intent`.
2. Leggi `docs/spec.md`. Se manca, fermati e suggerisci la skill `sdlc-spec`. Per i dettagli la spec ha la precedenza sull'intento.
3. Se la spec ha "Questioni aperte" che cambiano il piano, chiedile all'utente prima di proseguire.
4. Se `docs/plan.md` esiste già, chiedi se aggiornarlo o riscriverlo.
5. Esplora il repository: struttura, convenzioni, come si eseguono build e test, codice che si può riusare.
6. Se mancano informazioni che cambiano il piano, fai domande puntuali prima di scrivere.
7. Leggi `references/planning-checklist.md` e applicala.
8. Leggi `templates/plan-template.md` e scrivi `docs/plan.md` seguendolo.
9. Riassumi il piano all'utente e chiedi approvazione esplicita. Fermati qui: nessun codice finché l'utente non approva.
