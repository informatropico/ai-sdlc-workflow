# Changelog

Tutte le modifiche rilevanti a questo repository. Formato ispirato a [Keep a Changelog](https://keepachangelog.com/it/1.1.0/), versioni [SemVer](https://semver.org/lang/it/).

## [0.3.0] - 2026-12-18

### Aggiunto
- Skill `sdlc-discovery`: Domain Discovery in 4 passi validati uno alla volta (Domain Storytelling, EventStorming, Bounded Context Canvas con Ubiquitous Language, User Story Mapping), con un reference e un template per passo, diagrammi Mermaid facoltativi e template del glossario.
- `docs/GLOSSARY.md` nel progetto ospite come linguaggio comune condiviso.
- `sdlc-intent`: ponte con la Discovery, che promuove una slice della story map a feature e allinea i termini al glossario. Nel modello di `intent.md`, nuovo campo "Origine".
- `sdlc-spec`: controllo fisso di coerenza con `docs/GLOSSARY.md`.

### Modificato
- **Incompatibile**: `sdlc-intent`, `sdlc-spec` e `sdlc-plan` lavorano in `docs/features/<feature-slug>/` (`intent.md -> spec.md -> plan.md`) invece che in `docs/`. Se trovano i vecchi file propongono di spostarli.
- `sdlc-plan` legge `docs/GLOSSARY.md` per usare gli stessi termini nei task.
- Versione 0.3.0 in `plugin.json` e `gemini-extension.json`.

## [0.2.0] - 2026-12-18

### Aggiunto
- Skill `sdlc-spec`: trasforma `docs/intent.md` in `docs/spec.md` con l'Example Mapping e requisiti in sintassi EARS (`references/ears-syntax.md`, `templates/spec-template.md`).
- `sdlc-intent`: controllo di Story Splitting prima dell'intervista, con euristiche di taglio in `references/interview-guide.md`.

### Modificato
- `sdlc-intent`: il modello di `intent.md` ha le sezioni Problema, Risultato atteso, Utenti e sistemi coinvolti, Vincoli, Fuori ambito (con "Fette successive (candidate)"), Questioni aperte. Il passo successivo suggerito è `sdlc-spec`.
- `sdlc-plan`: richiede `docs/spec.md` oltre a `docs/intent.md`, ribadisce che non si scrive codice senza approvazione, e il modello di `plan.md` ha le sezioni Obiettivo, File da creare/modificare, Ordine dei task, Rischi e assunzioni tecniche, Proof.
- Versione 0.2.0 in `plugin.json` e `gemini-extension.json`.

## [0.1.0] - 2026-12-17

### Aggiunto
- Scheletro del repository come plugin Claude Code (con marketplace locale `ai-sdlc`) ed estensione Gemini CLI.
- Skill `sdlc-intent`: intervista breve per scrivere `docs/intent.md`.
- Skill `sdlc-plan`: produce `docs/plan.md` da `docs/intent.md` e `docs/spec.md`.
