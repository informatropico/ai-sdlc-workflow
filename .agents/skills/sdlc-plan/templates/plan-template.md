# Plan: <titolo breve>

_Ultimo aggiornamento: <AAAA-MM-GG> · Fonti: docs/features/<feature-slug>/intent.md, spec.md · Stato: <in attesa di approvazione / approvato>_

## Obiettivo
<Cosa verrà fatto e perché, in 3–5 righe, collegato all'intento e alla spec.>

## File da creare/modificare
| File | Azione | Motivo |
|---|---|---|
| `<percorso>` | nuovo / modifica / rimozione | <perché, con i requisiti coperti (R1, R2…)> |

## Ordine dei task
Ordinati per esecuzione. Ogni task è piccolo e verificabile da solo.

### 1. <Titolo del task>
- **Requisiti**: <R1, N1…>
- **Dipende da**: <nessuno / task N>
- **File**: `<percorso>`
- **Cosa**: <descrizione>
- **Verifica**: <test da scrivere prima, comando per eseguirlo, risultato atteso>

### 2. <Titolo del task>
- …

## Rischi e assunzioni tecniche
- **Rischio**: <cosa può andare storto> → <mitigazione>
- **Assunzione**: <cosa diamo per vero sul repository o sull'ambiente, e come verificarlo>

## Proof: test automatici di verifica
| Requisito | Test | Comando |
|---|---|---|
| R1 | `<percorso del test o nome del caso>` | `<comando ricavato dal repository>` |

<Come dimostrare end-to-end che i criteri di successo dell'intento sono soddisfatti. Eventuali controlli manuali, solo dove un test automatico non è possibile, con il motivo.>
