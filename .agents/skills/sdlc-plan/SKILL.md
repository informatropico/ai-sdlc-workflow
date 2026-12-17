---
name: sdlc-plan
description: Legge docs/intent.md (e docs/spec.md se esiste) e produce docs/plan.md con i file da toccare, l'ordine dei task e i test di verifica, prima di scrivere codice. Da usare quando l'intento è definito e l'utente vuole pianificare l'implementazione.
license: MIT
metadata:
  version: "0.1.0"
argument-hint: "[parte dell'intento da pianificare]"
---

# sdlc-plan

Produce `docs/plan.md`: un piano eseguibile, scritto **prima** di toccare il codice.

## Regole

- Non scrivere né modificare codice applicativo. L'unico file da scrivere è `docs/plan.md`.
- Non dare per scontati linguaggio, framework o comandi: ricavali dal repository (README, file di build, script, test esistenti).
- Ogni file citato nel piano deve esistere nel repository oppure essere marcato come nuovo.
- Ogni task ha almeno un modo concreto per verificarlo.

## Procedura

1. Leggi `docs/intent.md`. Se manca, fermati e suggerisci la skill `sdlc-intent`.
2. Leggi `docs/spec.md` se esiste: ha la precedenza sull'intento per i dettagli.
3. Se `docs/plan.md` esiste già, chiedi se aggiornarlo o riscriverlo.
4. Esplora il repository: struttura, convenzioni, come si eseguono build e test, codice che si può riusare.
5. Se mancano informazioni che cambiano il piano, fai domande puntuali prima di scrivere.
6. Leggi `references/planning-checklist.md` e applicala.
7. Leggi `templates/plan-template.md` e scrivi `docs/plan.md` seguendolo.
8. Riassumi il piano all'utente e chiedi approvazione prima di qualsiasi implementazione.
