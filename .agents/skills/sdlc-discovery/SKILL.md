---
name: sdlc-discovery
description: Guida una Domain Discovery in 4 passi obbligatori (Domain Storytelling, EventStorming, Bounded Context Canvas con glossario, User Story Mapping) e salva gli artefatti in docs/discovery/<context-slug>/ e docs/GLOSSARY.md, senza dettagli tecnici. Da usare prima di sdlc-intent, quando si affronta un dominio o un processo nuovo o poco chiaro, o quando l'utente chiede di esplorare il dominio.
license: MIT
metadata:
  version: "0.3.0"
argument-hint: "[nome del contesto o del processo da esplorare]"
---

# sdlc-discovery

Produce, nel progetto corrente, una mappa condivisa del dominio: cosa succede, chi lo fa, con quali parole, e in quali fette consegnarlo. Mai il **come** tecnico.

## Regole

- Nessun dettaglio tecnico: niente linguaggi, framework, librerie, database, architettura, nomi di file del codice.
- I 4 passi vanno fatti **in ordine** e **tutti**. Non saltarne e non anticiparne nessuno.
- Dopo ogni passo **fermati**: mostra l'artefatto e chiedi all'utente di validarlo. Senza un "sì" esplicito non passare al successivo.
- Leggi il file in `references/` di un passo solo quando inizi quel passo, mai prima.
- Una domanda alla volta. Non inventare risposte: i dubbi diventano Hotspot (passo 2) o assunzioni (passo 3).
- Se `docs/GLOSSARY.md` esiste, usa i suoi termini fin dal passo 1. Se l'utente usa un sinonimo, chiedi quale termine tenere.
- Ogni artefatto ha in testa `Stato: bozza` o `Stato: validato`. Il passo N parte solo se l'artefatto del passo N-1 è `validato`.

## Procedura

### Passo 0: contesto
1. Chiedi il nome del contesto o del processo da esplorare (o usa l'argomento) e ricava `<context-slug>`: minuscole, parole separate da trattini, senza accenti.
2. Se `docs/discovery/<context-slug>/` esiste già, leggi gli artefatti e riprendi dal primo mancante o in `bozza`, dopo averlo confermato con l'utente.
3. Se `docs/GLOSSARY.md` esiste, leggilo.

### Passo 1: Domain Storytelling
1. Leggi `references/01-domain-storytelling.md`.
2. Fatti raccontare l'happy path e trascrivilo come frasi numerate `Attore -> attività -> oggetto`, con annotazioni e scenari alternativi.
3. Leggi `templates/01-domain-story.md` e scrivi `docs/discovery/<context-slug>/01-domain-story.md`.
4. **Fermati** e chiedi la validazione. Se l'utente la dà, imposta `Stato: validato`.

### Passo 2: EventStorming (Process Modeling)
1. Leggi `references/02-event-storming.md`.
2. Ricava dalla storia validata la corsia `Read Model -> Attore -> Comando -> Sistema -> Evento di dominio -> Policy` e segna gli Hotspot.
3. Risolvi con l'utente gli Hotspot uno alla volta; quelli che restano aperti vanno elencati.
4. Leggi `templates/02-event-storming.md` e scrivi `docs/discovery/<context-slug>/02-event-storming.md`.
5. **Fermati** e chiedi la validazione.

### Passo 3: DDD Strategico (Bounded Context Canvas e Ubiquitous Language)
1. Leggi `references/03-bounded-context.md`.
2. Definisci con l'utente i confini (Principale, Separati sfiorati, Supporto), le responsabilità, le assunzioni e i termini del linguaggio comune.
3. Leggi `templates/03-context-canvas.md` e scrivi `docs/discovery/<context-slug>/03-context-canvas.md`.
4. Crea o aggiorna `docs/GLOSSARY.md` seguendo `templates/glossary.md`. Aggiungi o correggi le voci, non cancellare quelle di altri contesti.
5. **Fermati** e chiedi la validazione di canvas e glossario.

### Passo 4: User Story Mapping
1. Leggi `references/04-story-mapping.md`.
2. Costruisci il Backbone dalle attività e dagli eventi validati, poi distribuisci le storie nelle 3 slice.
3. Leggi `templates/04-story-map.md` e scrivi `docs/discovery/<context-slug>/04-story-map.md`.
4. **Fermati** e chiedi la validazione.

### Chiusura
Riassumi in 3–5 righe cosa è emerso e suggerisci la skill `sdlc-intent` per promuovere `Slice 1: Walking Skeleton` a feature.
