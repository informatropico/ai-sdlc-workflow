# Changelog

Tutte le modifiche rilevanti a questo repository. Formato ispirato a [Keep a Changelog](https://keepachangelog.com/it/1.1.0/), versioni [SemVer](https://semver.org/lang/it/).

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
