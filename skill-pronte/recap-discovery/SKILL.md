---
name: recap-discovery
description: >
  Trasforma la trascrizione di una call commerciale con un potenziale cliente in un'analisi a sei
  punti (chi è, i problemi da cui partire, cosa vuole ottenere, cosa gli è stato promesso, i
  prossimi passi, la lettura del commerciale) e, dopo il sì dell'utente, apre o aggiorna il
  progetto del cliente nel vault. Usala dopo una call di scoperta, quando l'utente chiede di
  analizzare la call con un nuovo cliente o scrive /recap-discovery. Non è per le call operative
  con clienti già acquisiti: per quelle c'è /recap-call.
---

# Recap di una call di scoperta

Dalla trascrizione di una call commerciale, un'analisi sempre con la stessa struttura, che serve a scrivere la proposta. Poi il progetto del cliente nel vault. **Un passo alla volta**: annuncia ogni file prima di scriverlo e aspetta il sì.

## Regole fisse

- **Non inventare.** Usa solo quello che c'è nella trascrizione. Un nome, una data o una cifra che manca è «da definire». Una deduzione si scrive come tale («*Ipotesi:* …»), mai come un fatto.
- **Niente minuti della call** nell'analisi né negli altri file: niente «(4:25)». La fonte è la trascrizione, e basta.
- **Una richiesta del cliente non è una decisione.** In `MEMORY.md` entra solo ciò che l'utente ha detto o deciso in call (per esempio «si parte da queste tre cose»), con data, motivo e fonte.
- **Prezzi e condizioni li decide l'utente.** Non proporre cifre se non te le chiede.
- **Niente invii, niente contatti.** Prepari bozze; manda chi le rilegge.
- **Niente letture fuori dal vault.** Se la trascrizione è altrove, chiedi di incollarla o di metterla in `0-Inbox/`.

## Passi

1. **Trascrizione.** Prendi quella indicata, cercala in `0-Inbox/` o chiedi di incollarla. Leggila per intero e di' in due righe chi parla, di quale azienda e la data della call. Se la data non è scritta, chiedila. Se il cliente ha già un progetto in `1-Projects/` (guarda anche `Home.md`), leggi il suo `CLAUDE.md` e `MEMORY.md`.

2. **Analisi in chat**, in sei punti:
   1. **Chi è il cliente**: azienda, dove, cosa fa, quante persone e con quali ruoli, chi è l'interlocutore, come è arrivato.
   2. **I suoi problemi, uno per uno**: solo quelli da cui si parte, ognuno con i suoi fatti e numeri (tempo perso, volumi, episodi concreti). **Restano fuori** i temi che il cliente stesso rimanda «a dopo».
   3. **Cosa vuole ottenere**: i risultati che cerca, le sue condizioni e paure. In fondo due righe fisse:
      - **Priorità**: quale problema mette per primo, o «non l'ha scelta» con le sue parole;
      - **Budget**: la cifra se l'ha detta; altrimenti cosa ha detto sui soldi e «la cifra non è ancora emersa».
   4. **Cosa gli è stato promesso**: ogni impegno preso dall'utente in call (proposta, scadenza, come sarà scritta, prezzi, richiamo). Le scadenze relative («entro questa settimana») diventano date con il giorno («venerdì 12 giugno 2026»).
   5. **I prossimi passi**: chi fa cosa e entro quando. Le decisioni che toccano all'utente (priorità, prezzo) segnate come sue; le informazioni mancanti per la proposta, con le due strade (chiederle al cliente o segnarle come da verificare).
   6. **La lettura del commerciale**: la call letta da un commerciale esperto, in tre parti:
      - **Leve**: dove conviene puntare con questo cliente per farlo decidere;
      - **Attenzioni**: i rischi per la trattativa (rinvii, altre persone che decidono, resistenze, prezzo);
      - **Tra le righe**: le cose importanti che il cliente non ha detto ma che si capiscono.

      Ogni voce ha tre righe:
      - **Detto:** il fatto, con le parole del cliente;
      - ***Ipotesi:*** la tua lettura, sempre marcata come ipotesi;
      - **Da chiedere:** la domanda precisa da fare al cliente per verificarla.

      Solo ipotesi che si appoggiano a qualcosa detto in call: niente supposizioni a vuoto. Due o tre voci per parte, le più utili per la proposta. Il punto 6 non entra mai in `MEMORY.md`: sono ipotesi, non decisioni.

   Chiedi: «Ti torna? Cosa togli, cosa aggiungi?». Correggi finché l'utente non dice «approvato».

3. **Proposta di salvataggio.** Elenca i file che scriverai e aspetta il sì:
   - **Progetto nuovo** in `1-Projects/Nome azienda/`, con il modello del vault (vedi `1-Projects/` per un esempio):
     - `CLAUDE.md`: di cosa si tratta (potenziale cliente, data della call, i problemi da cui partire), chi decide, regole del lavoro (come scrivergli, cosa resta fuori), limiti;
     - `MEMORY.md`: sezioni Decisioni, Insight, Numeri, solo con ciò che la call sostiene;
     - la mappa `Nome azienda.md`, con i link a tutti i file;
     - `attivita/AAAA-Www.md`: il diario della settimana, con `## Stato corrente` in cima (dove siamo, cosa blocca, prossimo passo) e sotto i giorni dal più recente;
     - una riga in `Home.md`, nella tabella Progetti.
   - **Progetto che esiste già**: niente scheda nuova; aggiorna mappa, diario e, solo per decisioni dell'utente, `MEMORY.md`.
   - **Sempre**: la trascrizione in `calls/AAAA-MM-GG - call di scoperta.md` (se è in `0-Inbox/` spostala; il testo non si tocca, aggiungi solo il blocco iniziale `tipo: trascrizione`) e l'analisi approvata in `calls/AAAA-MM-GG - analisi.md`, con il link alla trascrizione. Se un file esiste già, chiedi prima di sostituirlo.

   Ogni file inizia con il blocco:
   ```
   ---
   tipo: ...
   aggiornato: AAAA-MM-GG
   ---
   ```

4. **Salva**, dopo il sì. Collegamenti con `[[percorso/nome|testo]]`, solo verso note che esistono.

5. **Rileggi e verifica**: controlla che ogni collegamento porti a una nota esistente e che nessun file contenga minuti della call. Poi riassumi in tre righe cosa hai salvato e dove, e come verificarlo («apri Home: se vedi la riga del cliente…»). Chiudi chiedendo se preparare la bozza della proposta.
