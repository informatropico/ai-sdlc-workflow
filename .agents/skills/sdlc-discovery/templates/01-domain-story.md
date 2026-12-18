# Domain Story: <nome del contesto>

_Ultimo aggiornamento: <AAAA-MM-GG> · Prefisso: <PREFISSO> · Stato: <bozza / validato>_

## Caso raccontato
<Il caso concreto da cui parte la storia, in 1–2 frasi: chi, quando, cosa.>

## Happy path
1. <Attore> -> <attività> -> <oggetto di lavoro>
2. <Attore> -> <attività> -> <oggetto di lavoro> -> <altro attore>
3. …

## Annotazioni
- [n. <numero frase>] <regola, vincolo o osservazione>

## Scenari alternativi
- <Deviazione dall'happy path, in una riga>

<!-- Facoltativo: il diagramma riassume il testo sopra e non aggiunge informazioni. Cancella il blocco se non serve. -->
```mermaid
sequenceDiagram
    actor A as <Attore 1>
    actor B as <Attore 2>
    A->>A: 1. <attività> <oggetto>
    A->>B: 2. <attività> <oggetto>
    B->>B: 3. <attività> <oggetto>
```
