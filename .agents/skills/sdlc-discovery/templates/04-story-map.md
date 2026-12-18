# Story Map: <nome del contesto>

_Ultimo aggiornamento: <AAAA-MM-GG> · Fonti: 01-domain-story.md, 02-event-storming.md, 03-context-canvas.md · Prefisso: <PREFISSO> · Stato: <bozza / validato>_

## Backbone
1. **<Attività 1>**: <step 1.1>, <step 1.2>
2. **<Attività 2>**: <step 2.1>
3. **<Attività 3>**: <step 3.1>, <step 3.2>

## Matrice
Colonne: le attività del Backbone. Righe: le slice. In ogni cella, le storie con il loro identificativo `<PREFISSO>-S<slice>.<n>`; `—` se la slice non tocca quell'attività (non ammesso in Slice 1). Un identificativo promosso a feature non si riusa e non si rinumera.

| Slice | <Attività 1> | <Attività 2> | <Attività 3> |
|---|---|---|---|
| **Slice 1: Walking Skeleton** | <PREFISSO>-S1.1 <storia> | <PREFISSO>-S1.2 <storia> | <PREFISSO>-S1.3 <storia> |
| **Slice 2: Release Operativa v1** | <PREFISSO>-S2.1 <storia><br><PREFISSO>-S2.2 <storia> | <PREFISSO>-S2.3 <storia> | — |
| **Slice 3: Parcheggio** | <PREFISSO>-S3.1 <idea> | — | <PREFISSO>-S3.2 <idea> |

## Note sulle slice
- **Slice 1**: <perché questo è il percorso minimo end-to-end>
- **Slice 2**: <cosa la rende utilizzabile ogni giorno>
- **Slice 3**: <perché queste storie sono rimandate; Hotspot aperti collegati>

## Promozione a feature
Aggiornata da `sdlc-intent` quando una slice diventa una feature.
- <PREFISSO>-S1.1, <PREFISSO>-S1.2 → `docs/features/<feature-slug>/`
