# Story Map: <nome del contesto>

_Ultimo aggiornamento: <AAAA-MM-GG> · Fonti: 01-domain-story.md, 02-event-storming.md, 03-context-canvas.md · Stato: <bozza / validato>_

## Backbone
1. **<Attività 1>**: <step 1.1>, <step 1.2>
2. **<Attività 2>**: <step 2.1>
3. **<Attività 3>**: <step 3.1>, <step 3.2>

## Matrice
Colonne: le attività del Backbone. Righe: le slice. In ogni cella, le storie con il loro identificativo; `—` se la slice non tocca quell'attività (non ammesso in Slice 1).

| Slice | <Attività 1> | <Attività 2> | <Attività 3> |
|---|---|---|---|
| **Slice 1: Walking Skeleton** | S1.1 <storia> | S1.2 <storia> | S1.3 <storia> |
| **Slice 2: Release Operativa v1** | S2.1 <storia><br>S2.2 <storia> | S2.3 <storia> | — |
| **Slice 3: Parcheggio** | S3.1 <idea> | — | S3.2 <idea> |

## Note sulle slice
- **Slice 1**: <perché questo è il percorso minimo end-to-end>
- **Slice 2**: <cosa la rende utilizzabile ogni giorno>
- **Slice 3**: <perché queste storie sono rimandate; Hotspot aperti collegati>

## Promozione a feature
Aggiornata da `sdlc-intent` quando una slice diventa una feature.
- <Slice o storie> → `docs/features/<feature-slug>/`
