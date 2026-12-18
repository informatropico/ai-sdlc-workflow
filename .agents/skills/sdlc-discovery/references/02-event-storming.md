# EventStorming (Process Modeling)

Leggi questo file solo al passo 2 di `sdlc-discovery`.

Obiettivo: trasformare la storia validata in un processo preciso, fatto di decisioni, fatti e reazioni, e far emergere i punti non chiari.

## Grammatica della corsia

Ogni riga della corsia segue questo ordine:

`Read Model -> Attore -> Comando -> Sistema -> Evento di dominio -> Policy`

- **Read Model**: l'informazione che l'attore guarda per decidere ("saldo ferie residuo").
- **Attore**: chi decide, come nella storia del passo 1.
- **Comando**: l'intenzione, all'imperativo ("Invia richiesta di ferie").
- **Sistema**: chi riceve il comando e lo valida; un nome di dominio, non tecnico ("Gestione ferie").
- **Evento di dominio**: un fatto avvenuto, **al passato** ("Richiesta di ferie inviata").
- **Policy**: la reazione automatica o la regola, nella forma `Quando <evento>, allora <comando successivo>` ("Quando la richiesta di ferie è inviata, allora notifica il responsabile").

Non ogni riga ha tutti gli elementi: un evento può non avere policy, una policy può avviare il comando della riga successiva.

## Come ricavarla dalla storia

1. Per ogni frase della storia, chiediti quale **evento** la conclude e scrivilo al passato.
2. Ordina gli eventi nel tempo. Controlla che la sequenza abbia senso letta da sola.
3. Per ogni evento, risali al **comando** che lo causa e all'**attore** o alla **policy** che lo emette.
4. Aggiungi il **read model** solo dove l'attore deve guardare qualcosa per decidere.
5. Usa gli scenari alternativi del passo 1 per trovare eventi di rifiuto o di errore ("Richiesta di ferie rifiutata").

## Hotspot

Un Hotspot è un punto di dubbio, conflitto o mancanza: `⚠ H<n>: <domanda>` accanto alla riga interessata.

Esempi: "Chi decide se due richieste si sovrappongono?", "Cosa succede se il responsabile è assente?".

Risoluzione, uno alla volta:

- **Risolto**: l'utente risponde; aggiorna la corsia e annota la risposta.
- **Assunto**: l'utente accetta un'ipotesi; scrivila come assunzione, verrà verificata più avanti.
- **Aperto**: nessuno lo sa ora; resta nell'elenco con chi può rispondere.

## Errori tipici

- Eventi al presente o all'imperativo ("Invia richiesta"): sono comandi, non eventi.
- Eventi tecnici ("Record salvato"): chiedi che cosa è successo per il dominio.
- Policy senza "Quando… allora…": riscrivila in quella forma, oppure è una regola da annotare.
- Hotspot nascosti nel testo: ogni "forse", "dipende" o "di solito" è un Hotspot.
