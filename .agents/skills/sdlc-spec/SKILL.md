---
name: sdlc-spec
description: Trasforma docs/intent.md in docs/spec.md con l'Example Mapping (storia, regole di business, esempi concreti, domande aperte) e requisiti funzionali in sintassi EARS, senza dettagli tecnici. Da usare dopo sdlc-intent, quando l'intento è approvato e prima di pianificare l'implementazione con sdlc-plan.
license: MIT
metadata:
  version: "0.2.0"
argument-hint: "[parte dell'intento da specificare]"
---

# sdlc-spec

Produce `docs/spec.md`: **che cosa** deve fare il sistema, in modo verificabile e senza ambiguità. Ancora nessun **come**.

## Regole

- Nessun dettaglio tecnico: niente linguaggi, framework, librerie, architettura, nomi di file.
- Ogni requisito rimanda a una regola dell'Example Map, e ogni regola ha almeno un esempio concreto.
- Gli esempi usano valori reali e specifici ("un ordine da 120 €"), non generici ("un ordine grande").
- Non inventare risposte: ciò che non è chiaro diventa una domanda o un'assunzione esplicita.
- Non approvare la spec con domande bloccanti aperte.

## Procedura

1. Leggi `docs/intent.md`. Se manca, fermati e suggerisci la skill `sdlc-intent`.
2. Se `docs/spec.md` esiste già, leggilo e chiedi se aggiornarlo o riscriverlo.
3. **Example Mapping**, con l'utente, una domanda alla volta:
   1. **Storia**: riformula l'intento in una frase ("Come <utente>, voglio <azione>, per <beneficio>") e chiedi conferma.
   2. **Regole di business**: proponi le regole che ricavi dall'intento e chiedi quali mancano o sono sbagliate.
   3. **Esempi**: per ogni regola, 1–3 esempi concreti (contesto → azione → risultato), incluso almeno un caso in cui la regola blocca o rifiuta.
   4. **Domande e assunzioni**: raccogli ciò che resta incerto, comprese le "Questioni aperte" di `intent.md`.
4. Chiarisci con l'utente le domande prima di proseguire. Quelle che restano aperte diventano assunzioni esplicite, se l'utente le accetta, oppure restano in "Questioni aperte".
5. Se una regola ha troppi esempi o la mappa ha troppe regole, la storia è troppo grande: suggerisci di tornare a `sdlc-intent` per tagliarla.
6. Traduci regole ed esempi in requisiti funzionali. Leggi `references/ears-syntax.md` e scrivi ogni requisito con uno dei pattern EARS.
7. Aggiungi casi limite e requisiti non funzionali rilevanti (prestazioni percepite, accessibilità, sicurezza, normative), sempre osservabili e senza tecnologia.
8. Mostra all'utente la sintesi (regole, requisiti, questioni aperte) e chiedi approvazione.
9. Dopo l'approvazione, leggi `templates/spec-template.md` e scrivi `docs/spec.md` seguendolo.
10. Suggerisci come passo successivo la skill `sdlc-plan`.
