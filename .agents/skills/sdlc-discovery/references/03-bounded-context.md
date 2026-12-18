# DDD Strategico: Bounded Context Canvas e Ubiquitous Language

Leggi questo file solo al passo 3 di `sdlc-discovery`.

Obiettivo: stabilire i confini del contesto che stiamo esplorando e fissare un linguaggio comune, senza ambiguità, che tutte le fasi successive useranno.

## Bounded Context

Un contesto delimitato è un'area in cui ogni termine ha un solo significato. Lo stesso termine può significare cose diverse in contesti diversi ("Cliente" per le vendite e per l'assistenza).

Classifica i contesti emersi dalla corsia del passo 2:

- **Principale**: il contesto che stiamo esplorando, dove sta il valore. Uno solo.
- **Separati sfiorati**: contesti diversi con cui il principale scambia informazioni o eventi, ma che non controlliamo e non modelliamo ora.
- **Supporto**: contesti necessari ma non distintivi, spesso risolvibili con soluzioni già esistenti.

Per i separati sfiorati, annota **cosa entra** e **cosa esce** (comandi, eventi, informazioni), non come.

## Domande del Canvas

1. **Scopo**: in una frase, perché esiste questo contesto?
2. **Responsabilità**: quali decisioni prende? Quali regole fa rispettare? (dalle policy e dagli Hotspot risolti)
3. **Ingressi**: quali comandi ed eventi riceve, e da chi?
4. **Uscite**: quali eventi pubblica, e chi li usa?
5. **Fuori dai confini**: cosa non è responsabilità di questo contesto?
6. **Assunzioni**: cosa diamo per vero senza averlo verificato? Includi gli Hotspot "assunti" del passo 2.

## Ubiquitous Language

- Un termine per ogni concetto, un concetto per ogni termine.
- Usa le parole di chi lavora nel dominio, non quelle tecniche.
- Raccogli attori, oggetti di lavoro, eventi e regole che compaiono nella storia e nella corsia.
- Per ogni sinonimo emerso, l'utente sceglie il termine da tenere; gli altri vanno in "Sinonimi da evitare".
- Se un termine ha significati diversi in contesti diversi, crea una voce per contesto.

## Glossario

`docs/GLOSSARY.md` è condiviso da tutto il progetto e vive più a lungo della Discovery. Segui `templates/glossary.md`:

- Aggiungi le voci nuove e correggi quelle esistenti con il consenso dell'utente.
- Non cancellare voci di altri contesti.
- Tieni le voci in ordine alfabetico.

## Altri contesti del progetto

Prima di chiudere il passo, la skill esegue il Cross-Context Check (`references/cross-context-check.md`): confronta questo canvas con tutti gli altri `docs/discovery/*/03-context-canvas.md`. Tieni presente fin da subito quali attori, risorse e termini potrebbero essere in comune.

## Errori tipici

- Più contesti principali: si sta esplorando troppo; proponi di separare la Discovery.
- Confini definiti per tecnologia ("il front-end", "il database"): riportali a responsabilità di dominio.
- Definizioni circolari ("Ordine: un ordine effettuato"): chiedi cosa lo distingue da concetti simili.
