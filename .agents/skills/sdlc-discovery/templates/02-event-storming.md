# EventStorming: <nome del contesto>

_Ultimo aggiornamento: <AAAA-MM-GG> · Fonte: 01-domain-story.md · Prefisso: <PREFISSO> · Stato: <bozza / validato>_

## Corsia
Una riga per passo, in ordine di tempo. Gli elementi assenti si indicano con `—`.

1. **Read Model**: <informazione consultata> → **Attore**: <chi> → **Comando**: <Fai qualcosa> → **Sistema**: <nome di dominio> → **Evento**: <Qualcosa avvenuto> → **Policy**: Quando <evento>, allora <comando successivo>
2. **Read Model**: — → **Attore**: <Policy della riga 1> → **Comando**: <…> → **Sistema**: <…> → **Evento**: <…> → **Policy**: —
3. …

## Eventi alternativi
- <Evento di rifiuto o di errore al passato> (da scenario: <scenario alternativo>)

## Hotspot
- **H1** (riga <n>): <domanda> → <Risolto: risposta / Assunto: ipotesi / Aperto: chi può rispondere>

<!-- Facoltativo: il diagramma riassume il testo sopra e non aggiunge informazioni. Cancella il blocco se non serve. -->
```mermaid
flowchart LR
    RM1[/"Read Model: <…>"/] --> A1(["Attore: <…>"])
    A1 --> C1["Comando: <…>"]
    C1 --> S1{{"Sistema: <…>"}}
    S1 --> E1>"Evento: <…>"]
    E1 --> P1["Policy: Quando <…>, allora <…>"]
    P1 --> C2["Comando: <…>"]
```
