# Sintassi EARS

EARS (Easy Approach to Requirements Syntax) dà una forma fissa ai requisiti funzionali, così ognuno ha un solo significato e si può verificare.
Leggi questo file quando scrivi i requisiti di `docs/features/<feature-slug>/spec.md`.

Le parole chiave restano in inglese, il resto della frase è nella lingua della spec. `<system>` è il nome del sistema o del componente, come lo chiama l'utente.

## I 5 pattern

### 1. Ubiquitous: sempre vero
`The <system> shall <risposta>.`

> The <sistema prenotazioni> shall mostrare il prezzo totale in euro, IVA inclusa.

### 2. State-driven: vero finché dura uno stato
`While <precondizione>, the <system> shall <risposta>.`

> While il carrello è vuoto, the <sistema prenotazioni> shall tenere disattivato il pulsante "Paga".

### 3. Event-driven: risposta a un evento
`When <trigger>, the <system> shall <risposta>.`

> When l'utente conferma una prenotazione, the <sistema prenotazioni> shall inviare una ricevuta all'indirizzo email dell'utente.

### 4. Optional feature: solo se una funzionalità è presente
`Where <funzionalità>, the <system> shall <risposta>.`

> Where il pagamento rateale è attivo, the <sistema prenotazioni> shall mostrare l'importo di ogni rata.

### 5. Unwanted behaviour: errori e situazioni indesiderate
`If <trigger>, then the <system> shall <risposta>.`

> If il pagamento viene rifiutato, then the <sistema prenotazioni> shall mantenere la prenotazione in sospeso per 15 minuti.

## Combinare i pattern

Si possono combinare, nell'ordine `Where` → `While` → `When`/`If`:

> While l'utente non è autenticato, when apre la pagina di pagamento, the <sistema prenotazioni> shall chiedere l'accesso.

## Errori tipici

- **Più comportamenti in un requisito**: un `shall` per requisito. Due risposte sono due requisiti.
- **Parole vaghe**: "veloce", "facile", "adeguato", "se possibile". Sostituiscile con valori misurabili o spostale in "Questioni aperte".
- **Soluzione al posto del comportamento**: "shall salvare in una tabella" descrive il come. Scrivi cosa osserva chi usa il sistema.
- **Errori dimenticati**: per ogni `When` chiediti se serve un `If … then` per il caso in cui qualcosa va storto.
- **Requisito senza esempio**: se non sai scrivere un esempio concreto che lo verifica, il requisito non è ancora chiaro.
