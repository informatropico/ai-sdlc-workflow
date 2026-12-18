# Bounded Context Canvas: <nome del contesto>

_Ultimo aggiornamento: <AAAA-MM-GG> · Fonti: 01-domain-story.md, 02-event-storming.md · Stato: <bozza / validato>_

## Scopo
<Perché esiste questo contesto, in una frase.>

## Confini

### Principale
- **<Nome del contesto>**: <responsabilità in una riga>

### Separati sfiorati
- **<Nome>**: entra <comando/evento/informazione>, esce <comando/evento/informazione>

### Supporto
- **<Nome>**: <cosa fornisce al principale>

## Responsabilità del contesto principale
- <Decisione o regola che il contesto fa rispettare>

## Ingressi e uscite
- **Ingressi**: <comandi ed eventi ricevuti, e da chi>
- **Uscite**: <eventi pubblicati, e chi li usa>

## Fuori dai confini
- <Cosa non è responsabilità di questo contesto>

## Assunzioni
- <Assunzione non verificata, con l'Hotspot di origine se c'è (H<n>)>

## Linguaggio comune
Termini di questo contesto, aggiunti o aggiornati in `docs/GLOSSARY.md`:
- <Termine>, <Termine>, …

<!-- Facoltativo: il diagramma riassume il testo sopra e non aggiunge informazioni. Cancella il blocco se non serve. -->
```mermaid
flowchart LR
    subgraph P["Principale"]
        CP["<Nome del contesto>"]
    end
    SF1["Separato sfiorato: <Nome>"] -- "<ingresso>" --> CP
    CP -- "<uscita>" --> SF1
    SUP["Supporto: <Nome>"] -.-> CP
```
