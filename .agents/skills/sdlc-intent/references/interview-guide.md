# Guida all'intervista

Leggi questo file solo quando le risposte dell'utente sono vaghe o troppo tecniche, oppure quando la richiesta va tagliata (sezione "Story Splitting").

## Domande di approfondimento

| Se la risposta è… | Chiedi… |
|---|---|
| Vaga ("migliorare l'esperienza") | "Puoi farmi un esempio concreto di una situazione che oggi va male?" |
| Una soluzione ("aggiungere una cache") | "Che cosa succede oggi senza? Chi se ne accorge?" |
| Troppo ampia | "Se potessi consegnare solo una parte, quale sceglieresti?" |
| Senza misura ("deve essere veloce") | "Come ti accorgeresti che è abbastanza veloce?" |
| Senza utenti | "Chi sarebbe il primo a lamentarsi se non lo facessimo?" |

## Segnali di risposta tecnica

Nomi di linguaggi, framework, database, servizi cloud, pattern architetturali, file o funzioni.
Quando li senti, non trascriverli nell'intento: chiedi quale bisogno soddisfano.
Se l'utente ha un vincolo tecnico reale (per esempio "deve girare sul sistema esistente"),
annotalo in "Vincoli" con parole non tecniche, oppure in "Questioni aperte" da chiarire nelle fasi successive.

## Criteri di successo validi

Un buon criterio è osservabile da chi usa il risultato, verificabile con un sì o un no, e non dice come è implementato.

## Story Splitting

Una fetta verticale attraversa tutto ciò che serve per dare un risultato a qualcuno, anche se piccolo. Non è mai uno strato tecnico ("prima i dati, poi l'interfaccia").

Modi per tagliare:

- **Per tipo di utente**: prima chi ne ha più bisogno, gli altri dopo.
- **Per regola**: prima il caso con una sola regola, le varianti dopo.
- **Prima il caso felice**: il percorso senza errori, poi eccezioni e casi limite.
- **Per passo del flusso**: un solo passo del processo, completo, invece di tutti i passi a metà.
- **Per dati**: prima un tipo di dato o una sorgente, le altre dopo.

Domanda utile: "Se potessi consegnare solo una di queste fette la prossima settimana, quale useresti subito?"
