---
name: sdlc-spec
description: Trasforma docs/features/<feature-slug>/intent.md in spec.md nella stessa cartella con l'Example Mapping (storia, regole di business, esempi concreti, domande aperte) e requisiti funzionali in sintassi EARS, coerenti con docs/GLOSSARY.md e senza dettagli tecnici. Da usare dopo sdlc-intent, quando l'intento è approvato e prima di pianificare l'implementazione con sdlc-plan.
license: MIT
metadata:
  version: "0.4.0"
argument-hint: "[feature-slug o parte dell'intento da specificare]"
---

# sdlc-spec

Produce `docs/features/<feature-slug>/spec.md`: **che cosa** deve fare il sistema, in modo verificabile e senza ambiguità. Ancora nessun **come**.

## Regole

- Nessun dettaglio tecnico: niente linguaggi, framework, librerie, architettura, nomi di file.
- Ogni requisito rimanda a una regola dell'Example Map, e ogni regola ha almeno un esempio concreto.
- Gli esempi usano valori reali e specifici ("un ordine da 120 €"), non generici ("un ordine grande").
- Se esiste `docs/GLOSSARY.md`, ogni termine di dominio della spec è un termine del glossario, usato con lo stesso significato.
- Non inventare risposte: ciò che non è chiaro diventa una domanda o un'assunzione esplicita.
- Non approvare la spec con domande bloccanti o Hotspot bloccanti aperti.
- Le storie di origine si citano con l'identificativo completo, prefisso incluso (`PASS-S1.1`), come in `intent.md`.

## Procedura

1. Individua la feature: se l'argomento è un `<feature-slug>`, usalo; se in `docs/features/` c'è una sola cartella, usa quella; se ce ne sono più, chiedi quale.
2. Leggi `docs/features/<feature-slug>/intent.md`. Se manca, fermati e suggerisci la skill `sdlc-intent`. Se trovi solo il vecchio `docs/intent.md`, proponi di spostarlo in `docs/features/<feature-slug>/` e non spostarlo senza conferma.
3. Se `docs/features/<feature-slug>/spec.md` esiste già, leggilo e chiedi se aggiornarlo o riscriverlo.
4. Leggi `docs/GLOSSARY.md` se esiste. Se l'intento ha come origine una Discovery, leggi anche `02-event-storming.md` di quel contesto: eventi, policy e Hotspot sono una buona base per regole ed esempi.
5. **Example Mapping**, con l'utente, una domanda alla volta:
   1. **Storia**: riformula l'intento in una frase ("Come <utente>, voglio <azione>, per <beneficio>") e chiedi conferma.
   2. **Regole di business**: proponi le regole che ricavi dall'intento e chiedi quali mancano o sono sbagliate. Se l'intento viene da una story map, indica per ogni regola la storia di origine (`Regola A (PASS-S1.2)`).
   3. **Esempi**: per ogni regola, 1–3 esempi concreti (contesto → azione → risultato), incluso almeno un caso in cui la regola blocca o rifiuta.
   4. **Domande e assunzioni**: raccogli ciò che resta incerto, comprese le "Questioni aperte" di `intent.md`.
6. Chiarisci con l'utente le domande prima di proseguire. Quelle che restano aperte diventano assunzioni esplicite, se l'utente le accetta, oppure restano in "Questioni aperte".
7. Se una regola ha troppi esempi o la mappa ha troppe regole, la storia è troppo grande: suggerisci di tornare a `sdlc-intent` per tagliarla.
8. Traduci regole ed esempi in requisiti funzionali. Leggi `references/ears-syntax.md` e scrivi ogni requisito con uno dei pattern EARS.
9. Aggiungi casi limite e requisiti non funzionali rilevanti (prestazioni percepite, accessibilità, sicurezza, normative), sempre osservabili e senza tecnologia.
10. **Controllo del glossario** (sempre, se `docs/GLOSSARY.md` esiste). Rileggi storia, regole, esempi e requisiti:
    - un sinonimo da evitare si sostituisce con il termine del glossario;
    - un termine usato con un significato diverso dalla sua definizione va chiarito con l'utente: o si cambia la spec, o si corregge la voce del glossario;
    - un termine di dominio nuovo si propone all'utente con una definizione e, se confermato, si aggiunge a `docs/GLOSSARY.md` seguendo `../sdlc-discovery/templates/glossary.md`.
    Elenca all'utente cosa hai sostituito o aggiunto.
11. **Cross-Context Check** (sempre, se esistono canvas in `docs/discovery/*/03-context-canvas.md`). Leggi `../sdlc-discovery/references/cross-context-check.md` ed eseguilo sulla bozza della spec, escludendo il canvas del contesto di origine e ripartendo da "Impatti su altri contesti" di `intent.md`. Le regole e i requisiti possono far emergere impatti che l'intento non mostrava (per esempio nuove attività sugli stessi orari o risorse).
    - Ogni impatto diventa una regola, un requisito, un caso limite o una questione aperta, ed è riportato in "Impatti su altri contesti".
    - Gli Hotspot bloccanti vanno risolti con l'utente prima dell'approvazione; se richiedono di ripensare un contesto, suggerisci di tornare a `sdlc-discovery` e fermati.
12. Mostra all'utente la sintesi (regole, requisiti, questioni aperte, esito dei controlli del glossario e Cross-Context) e chiedi approvazione.
13. Dopo l'approvazione, leggi `templates/spec-template.md` e scrivi `docs/features/<feature-slug>/spec.md` seguendolo.
14. Suggerisci come passo successivo la skill `sdlc-plan`.
