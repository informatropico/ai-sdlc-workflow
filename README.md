# ai-sdlc-workflow

Il mio metodo AI-SDLC personale, distribuito come **plugin di Claude Code** ed **estensione di Gemini CLI**. Le skill seguono lo standard [Agent Skills](https://agentskills.io) e restano agnostiche rispetto allo stack: nessuna regola di linguaggio o framework.

## Il metodo

Ogni passo produce un documento nel progetto, in `docs/`, che diventa l'input del passo successivo.

```
sdlc-discovery  ->  sdlc-intent  ->  sdlc-spec  ->  sdlc-plan
 (facoltativo)       (per feature)
```

| Passo | Skill | Output | Contenuto |
|---|---|---|---|
| 0 | `sdlc-discovery` | `docs/discovery/<context-slug>/01…04-*.md`, `docs/GLOSSARY.md` | Domain Storytelling, EventStorming, Bounded Context Canvas con glossario, User Story Mapping. Si valida ogni passo prima del successivo |
| 1 | `sdlc-intent` | `docs/features/<feature-slug>/intent.md` | Cosa e perché, senza dettagli tecnici: promuove una slice della story map, oppure intervista e Story Splitting |
| 2 | `sdlc-spec` | `docs/features/<feature-slug>/spec.md` | Example Mapping e requisiti in sintassi EARS, coerenti con il glossario |
| 3 | `sdlc-plan` | `docs/features/<feature-slug>/plan.md` | File da toccare, ordine dei task, rischi, test automatici di verifica |

- La Discovery è facoltativa ma consigliata per domini nuovi o poco chiari. Si fa una volta per contesto; da una story map nascono più feature.
- Ogni skill si ferma se manca il documento del passo precedente della stessa feature. `sdlc-plan` non scrive codice: chiede approvazione esplicita sul piano.
- `docs/GLOSSARY.md` è il linguaggio comune del progetto: la Discovery lo crea, `sdlc-intent` e `sdlc-spec` lo controllano e lo aggiornano, così i termini non cambiano da una slice all'altra.
- Ogni contesto ha un **prefisso** univoco (per esempio `PASS`, `LEZ`), scelto all'inizio della Discovery. Le storie della story map si chiamano `<PREFISSO>-S<slice>.<n>` (`PASS-S1.1`) e con questo identificativo completo compaiono in `intent.md`, in `spec.md` e nella "Promozione a feature" della story map, anche quando nel progetto ci sono più Discovery.
- **Cross-Context Check**: `sdlc-discovery` (prima di validare il canvas), `sdlc-intent` e `sdlc-spec` (prima di finalizzare) confrontano il lavoro con tutti gli altri `docs/discovery/*/03-context-canvas.md` e con il glossario. Termini in conflitto, risorse contese o assunzioni contraddittorie diventano **Hotspot bloccanti** (`PASS-HB1`): finché l'utente non li decide, la skill non va avanti.

### Documenti nel progetto ospite

```
docs/
├── GLOSSARY.md                    # linguaggio comune, condiviso da tutte le feature
├── discovery/
│   └── <context-slug>/
│       ├── 01-domain-story.md
│       ├── 02-event-storming.md
│       ├── 03-context-canvas.md
│       └── 04-story-map.md        # slice da promuovere a feature
└── features/
    └── <feature-slug>/
        ├── intent.md
        ├── spec.md
        └── plan.md
```

## Architettura

### Perché un repository separato

- **Una sola fonte**: il metodo vive qui ed è condiviso da tutti i progetti, invece di essere copiato in ognuno.
- **Versionato**: ogni modifica ha una versione e un changelog; i progetti scelgono quando aggiornare.
- **Agnostico**: qui non c'è nulla di specifico di un linguaggio o framework. Le regole di stack restano nei repository dei progetti (per esempio nei loro `CLAUDE.md` / `GEMINI.md`).
- **Nessun inquinamento**: i repository dei progetti non contengono copie delle skill, solo i documenti prodotti in `docs/`.

### Struttura

```
ai-sdlc-workflow/
├── .claude-plugin/
│   ├── plugin.json          # manifest del plugin Claude Code
│   └── marketplace.json     # marketplace locale "ai-sdlc"
├── gemini-extension.json    # manifest dell'estensione Gemini CLI
├── .agents/skills/          # FONTE CANONICA delle skill (standard agentskills.io)
│   ├── sdlc-discovery/
│   │   ├── SKILL.md
│   │   ├── templates/       # modelli dei documenti, caricati solo al momento di scriverli
│   │   └── references/      # guide di approfondimento, caricate solo quando servono
│   ├── sdlc-intent/ …
│   ├── sdlc-spec/ …
│   └── sdlc-plan/ …
├── skills -> .agents/skills # symlink: cartella predefinita letta da Claude Code e Gemini CLI
├── CHANGELOG.md
└── README.md
```

Claude Code e le estensioni Gemini CLI cercano le skill nella cartella `skills/` alla radice. Le skill si modificano **solo** in `.agents/skills/`; il symlink `skills` le espone a entrambi i tool senza duplicarle.

> **Windows**: serve `git config core.symlinks true` (e i permessi per creare symlink) prima di clonare, altrimenti `skills` diventa un file di testo.

## Installazione in Claude Code

**Installazione da GitHub (consigliata):**

```text
/plugin marketplace add informatropico/ai-sdlc-workflow
/plugin install ai-sdlc-workflow@ai-sdlc
```

In alternativa, dal terminale e con scope di progetto (la scelta viene scritta in `.claude/settings.json` del progetto e condivisa con chi lo clona):

```bash
claude plugin marketplace add informatropico/ai-sdlc-workflow
claude plugin install ai-sdlc-workflow@ai-sdlc --scope project
```

**Da una copia locale** (per sviluppare il metodo stesso). Sostituisci `/percorso/ai-sdlc-workflow` con il percorso assoluto del clone:

```bash
# Solo per la sessione corrente
claude --plugin-dir /percorso/ai-sdlc-workflow
```

```text
/plugin marketplace add /percorso/ai-sdlc-workflow
/plugin install ai-sdlc-workflow@ai-sdlc
```

Le skill si invocano come `/ai-sdlc-workflow:sdlc-discovery`, `/ai-sdlc-workflow:sdlc-intent`, `/ai-sdlc-workflow:sdlc-spec` e `/ai-sdlc-workflow:sdlc-plan`, oppure Claude le usa da solo quando la richiesta corrisponde alla loro descrizione.

## Installazione in Gemini CLI

**Installazione da GitHub (consigliata, bloccata su una versione):**

```bash
gemini extensions install https://github.com/informatropico/ai-sdlc-workflow --ref v0.4.0
```

Sostituisci `v0.4.0` con il tag più recente (vedi `CHANGELOG.md`).

**Collegamento live a una copia locale** (per sviluppare il metodo: le modifiche sono subito visibili):

```bash
gemini extensions link /percorso/ai-sdlc-workflow
```

**Solo le skill, senza estensione** (dentro una sessione Gemini):

```text
/skills link /percorso/ai-sdlc-workflow/.agents/skills
```

Verifica con `/skills list` (in sessione) o `gemini skills list --all`.

## Aggiornamento nei progetti

Quando il metodo evolve:

1. Modifica le skill in `.agents/skills/`.
2. Aggiorna **insieme** la versione in `.claude-plugin/plugin.json` e `gemini-extension.json`, e aggiungi una voce in `CHANGELOG.md`.
3. Fai commit, crea un tag e pubblica entrambi: `git tag -a v0.4.0 -m "v0.4.0"` poi `git push origin main v0.4.0`.

Poi, lato progetti:

| Tool | Come è installato | Come aggiornare |
|---|---|---|
| Claude Code | `--plugin-dir` | Niente: legge sempre i file correnti |
| Claude Code | marketplace (GitHub o locale) | `/plugin marketplace update ai-sdlc`, poi riavvia la sessione. Con il `version` impostato, Claude Code tiene la versione installata finché non la cambi: ricordati il passo 2 |
| Gemini CLI | `extensions link` | Niente: il collegamento è live |
| Gemini CLI | `extensions install` | `gemini extensions update ai-sdlc-workflow` (oppure `--all`). Se l'estensione è bloccata su un tag e non passa al nuovo, reinstallala: `gemini extensions uninstall ai-sdlc-workflow`, poi `install … --ref v0.4.0` |

Dopo l'aggiornamento, controlla con `/skills list` (Gemini) o con `/` seguito da `ai-sdlc-workflow:` (Claude Code) che compaiano tutte le skill, compresa `sdlc-discovery`.

### Note per il passaggio a v0.4.0

- Le story map create con la v0.3.0 hanno identificativi senza prefisso (`S1.1`). `sdlc-discovery` e `sdlc-intent` se ne accorgono e propongono di aggiungere il prefisso a tutti gli identificativi, comprese le feature già promosse; non lo fanno senza conferma.
- I canvas esistenti non hanno le sezioni "Relazioni con altri contesti" e "Hotspot bloccanti": vengono aggiunte al primo Cross-Context Check che li coinvolge.
- `intent.md` e `spec.md` hanno una nuova sezione "Impatti su altri contesti"; i file esistenti restano validi.

### Note per il passaggio a v0.3.0

- Nuova skill `sdlc-discovery`, a monte di `sdlc-intent`, che scrive in `docs/discovery/<context-slug>/` e in `docs/GLOSSARY.md`.
- **Modifica incompatibile**: intent, spec e plan si spostano da `docs/` a `docs/features/<feature-slug>/`, anche senza Discovery. Nei progetti esistenti sposta i file con, per esempio, `mkdir -p docs/features/<feature-slug> && git mv docs/intent.md docs/spec.md docs/plan.md docs/features/<feature-slug>/` (solo quelli che esistono). Se non lo fai, le skill trovano i vecchi file e propongono di spostarli, ma non lo fanno da sole.
- `sdlc-intent` e `sdlc-spec` controllano i termini con `docs/GLOSSARY.md`, quando esiste.

### Note per il passaggio a v0.2.0

- Nuova skill `sdlc-spec` tra `sdlc-intent` e `sdlc-plan`.
- `sdlc-plan` ora **richiede** `docs/spec.md`: nei progetti che hanno solo `docs/intent.md`, esegui prima `sdlc-spec`.
- Il modello di `docs/intent.md` ha nuove sezioni ("Utenti e sistemi coinvolti", "Questioni aperte", "Fette successive (candidate)"). I file esistenti restano validi; `sdlc-intent` li riallinea al prossimo aggiornamento.

## Aggiungere una skill

1. Crea `.agents/skills/<nome-skill>/SKILL.md`. Il nome della cartella deve coincidere con il campo `name`.
2. Frontmatter: `name` e `description` obbligatori. La `description` dice cosa fa la skill **e quando usarla**: è l'unica parte sempre caricata.
3. Tieni `SKILL.md` breve (procedura e regole). Sposta modelli in `templates/` e approfondimenti in `references/`, e indica nel corpo **quando** leggerli (progressive disclosure).
4. Usa solo campi dello standard agentskills.io; campi specifici di Claude Code (per esempio `argument-hint`) sono ammessi e Gemini li ignora.
5. Nessuna regola di stack: se una skill ha bisogno di comandi di build o test, li ricava dal progetto.
6. Verifica con `claude plugin validate /percorso/ai-sdlc-workflow`.

## Risoluzione problemi

- **`claude plugin validate` avvisa che `skills` è un symlink**: è atteso. Claude Code carica un symlink se punta dentro la cartella del plugin, come in questo caso. Il validatore elenca comunque le skill trovate nella sezione "Provides".
- **Claude Code non vede le skill dopo l'installazione**: controlla che il symlink sia relativo (`readlink skills` deve dare `.agents/skills`). Come ultima risorsa, sostituisci il symlink con una copia di `.agents/skills`, ricordando che a quel punto va tenuta sincronizzata.
- **Gemini non vede le skill dell'estensione**: controlla che `ls skills/` mostri le cartelle delle skill (symlink risolto).
