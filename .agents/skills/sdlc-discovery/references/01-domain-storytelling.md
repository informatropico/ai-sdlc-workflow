# Domain Storytelling

Leggi questo file solo al passo 1 di `sdlc-discovery`.

Obiettivo: capire il processo come lo racconta chi lo vive, con le sue parole, in un esempio concreto.

## Grammatica

Ogni frase è numerata e ha la forma:

`N. <Attore> -> <attività> -> <oggetto di lavoro> [-> <altro attore>]`

- **Attore**: persona, ruolo o sistema esterno che agisce ("Cliente", "Ufficio acquisti", "Sistema di pagamento").
- **Attività**: un verbo all'indicativo presente ("invia", "approva", "controlla").
- **Oggetto di lavoro**: la cosa su cui si agisce ("ordine", "fattura", "richiesta di ferie").

Esempio:

1. Dipendente -> compila -> richiesta di ferie
2. Dipendente -> invia -> richiesta di ferie -> Responsabile
3. Responsabile -> approva -> richiesta di ferie
4. Ufficio personale -> registra -> ferie approvate

## Come condurre l'intervista

1. Chiedi un caso **concreto e recente**, non il processo "in generale": "Raccontami l'ultima volta che è successo."
2. Racconta solo l'**happy path**: tutto va bene, nessuna eccezione. Le eccezioni si annotano a parte.
3. Rileggi ogni frase all'utente e correggi le parole: usa le sue, non sinonimi tuoi.
4. Fermati quando l'oggetto di lavoro arriva al suo esito finale.

## Annotazioni

Regole, vincoli e osservazioni legati a una frase: `[n. 3] Il responsabile ha 2 giorni lavorativi per rispondere.`

## Scenari alternativi

Ogni deviazione dall'happy path, in una riga: "Il responsabile rifiuta la richiesta", "Il dipendente annulla prima dell'approvazione". Non si sviluppano ora: diventano input per EventStorming e Story Mapping.

## Errori tipici

- Frasi senza attore ("la richiesta viene approvata"): chiedi chi la approva.
- Attività tecniche ("salva nel database", "chiama l'API"): chiedi cosa fa la persona o cosa ottiene.
- Storia generica con "a volte" o "di solito": torna al caso concreto.
- Più di 15–20 frasi: probabilmente sono più storie; proponi di separarle.
