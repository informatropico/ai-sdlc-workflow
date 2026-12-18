# Checklist di pianificazione

Applicala prima di scrivere `docs/features/<feature-slug>/plan.md`.

## Copertura
- [ ] Ogni criterio di successo dell'intento è coperto da almeno un task e da una verifica.
- [ ] Ogni requisito EARS della spec (R…) e ogni caso limite o non funzionale (N…) ha almeno un task e un test in "Proof".
- [ ] Le assunzioni della spec non sono contraddette dal piano.
- [ ] Task e test usano i termini di `docs/GLOSSARY.md`, se esiste.
- [ ] Ciò che l'intento mette fuori ambito non compare nei task.

## Task
- [ ] Ogni task si completa e si verifica da solo, in una sessione di lavoro breve.
- [ ] Le dipendenze tra task sono esplicite e l'ordine le rispetta.
- [ ] I task più rischiosi o incerti vengono prima, così i problemi emergono presto.

## Test prima del codice
- [ ] Per ogni task è scritto quale test (nuovo o esistente) lo verifica.
- [ ] Dove possibile, il test viene scritto prima dell'implementazione e fallisce all'inizio.
- [ ] I comandi di test vengono dal repository, non da supposizioni.

## Repository
- [ ] I percorsi citati esistono, oppure sono marcati come nuovi.
- [ ] Il codice esistente riutilizzabile è indicato con il suo percorso.
- [ ] Le convenzioni del progetto (struttura, nomi, stile) sono rispettate.

## Chiusura
- [ ] Rischi e domande aperte sono elencati, non nascosti.
- [ ] Il piano chiede approvazione prima dell'implementazione.
