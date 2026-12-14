---
name: crea-proposta
description: >
  Scrive la proposta commerciale per un potenziale cliente partendo dal recap (o analisi) della call
  di scoperta in calls/ del suo progetto: sei sezioni (il problema, la proposta, cosa faccio e cosa
  non faccio, cosa consegno, il prezzo, i termini), in italiano semplice e con il tono dell'utente,
  da far leggere a un titolare di piccola azienda. Chiede all'utente priorità e prezzo, mostra la
  bozza in chat e, dopo il sì, la salva in reports/. Usala per «scrivi la proposta per X», «prepara la proposta»,
  «bozza della proposta», /crea-proposta. Non è per rinnovi o clienti che hanno già firmato.
---

# Proposta dopo una call di scoperta

Dal recap della call, una proposta pronta da rileggere e mandare. È il passo che segue `recap-discovery`. **Un passo alla volta**: aspetta la risposta dell'utente dopo ogni passo e annuncia ogni file prima di scriverlo.

## Regole fisse

- **Non inventare.** Usa solo ciò che c'è nel recap, nella trascrizione, nel `CLAUDE.md` e nel `MEMORY.md` del progetto. Un dato che manca si chiede all'utente o si scrive nella proposta come «da verificare insieme».
- **Priorità, prezzo, forma di pagamento, tempi e validità li decide l'utente.** La procedura li chiede, non li propone da sola. Se l'utente chiede un consiglio, dallo marcato come proposta, motivato con le parole del cliente, e aspetta il sì. Nessuna cifra entra nella bozza se l'utente non l'ha detta.
- **Le ipotesi restano interne.** La «lettura del commerciale» del recap (leve, attenzioni, tra le righe) guida come si scrive, ma non entra nel testo come fatto e non si cita al cliente.
- **Niente che il cliente non deve leggere:** parole come «ipotesi» o «leve», giudizi sui suoi collaboratori, i concorrenti, i dubbi del commerciale.
- **Niente minuti della call** nel testo.
- **Niente invii.** La proposta è una bozza: la rilegge e la manda l'utente.

## Il tono

- Si scrive a un **titolare di una piccola azienda**, non all'ufficio acquisti di una multinazionale: frasi corte, parole di tutti i giorni, del «lei».
- I numeri sono **quelli del cliente**: le sue serate, le sue ore, il lavoro che ha perso. Niente percentuali astratte.
- **Niente gergo e niente inglese:** niente «deliverable», «workflow», «implementazione», «soluzione AI», «ottimizzare i processi». Si dice cosa succede: «il preventivo lo scrive lo strumento, lei lo rilegge».
- **Si legge in cinque minuti:** circa una pagina.
- **Il tono è quello dell'utente.** Se nel vault c'è `_claude/STYLE.md`, segui quello. Se non c'è, prendilo dalle sue battute nella trascrizione della call di scoperta dello stesso cliente: prima di scrivere, rileggile e ricava 3-5 tratti (come apre, come rassicura, che immagini usa, come parla di soldi). Riusa i suoi modi di dire quando calzano, senza copiarli tutti.

## Passi

1. **Fonti.** Trova il cliente in `1-Projects/` (guarda anche `Home.md`). Leggi, uno alla volta:
   - il `CLAUDE.md` e il `MEMORY.md` del progetto;
   - il recap più recente in `calls/` (`AAAA-MM-GG - analisi.md` o `AAAA-MM-GG - recap.md`);
   - la trascrizione collegata (`AAAA-MM-GG - call di scoperta.md`), per le parole del cliente e, se manca `_claude/STYLE.md`, per il tono dell'utente;
   - `_claude/PROFILO.md`, per il nome dell'utente e il suo lavoro, e `_claude/STYLE.md` se c'è;
   - una proposta già scritta in un altro progetto, se c'è (per esempio in `1-Projects/*/reports/`), come modello di forma e lunghezza: mai per copiarne prezzi o contenuti.

   Se manca il recap, proponi di farlo prima con `recap-discovery`. Poi di' in due righe: il cliente, la data della call, cosa è stato promesso sulla proposta (scadenza con il giorno, come deve essere scritta).

2. **Le decisioni dell'utente.** Elenca ciò che serve e che decide lui, e chiedilo **una domanda alla volta**:
   - **da cosa si parte**, cioè l'ordine delle fasi. Se il cliente ha detto «mi dica lei», porta le sue parole e, se l'utente lo chiede, una proposta motivata;
   - **il prezzo e la forma** (totale, a fasi, quando si paga), più IVA o no;
   - **i tempi** di partenza e di consegna;
   - **fino a quando vale** la proposta;
   - **le informazioni mancanti** segnate nel recap: chiedere se scriverle nella proposta come «da verificare insieme» o se l'utente le chiede prima al cliente.

3. **Bozza in chat**, con questa struttura:

   - **In testa:** titolo «Proposta per [azienda]», per chi (nome del titolare), da chi (il nome dell'utente, come in `_claude/PROFILO.md`), la data, il richiamo alla call. Una riga: «Si legge in cinque minuti.»
   - **1. Il problema:** i problemi da cui si parte, uno per uno, con i numeri e le parole del cliente. Restano fuori quelli che lui stesso ha rimandato.
   - **2. La mia proposta:** come lo risolvo, in parole semplici. Come si usa lo strumento (scrivendo in italiano, niente da imparare) e cosa non cambia (per esempio: nessuno perde il posto, niente parte senza che una persona lo rilegga).
   - **3. Cosa faccio e cosa non faccio:** dentro, le fasi nell'ordine deciso dall'utente; fuori, per dopo, i temi che il cliente ha rimandato, con la frase «se più avanti volete aggiungerne uno, è una proposta a parte».
   - **4. Cosa consegno:** cosa avrà in mano a ogni fase (lo strumento provato sul suo lavoro vero, una guida breve, un incontro di prova).
   - **5. Il prezzo:** solo le cifre decise dall'utente, con la forma di pagamento.
   - **6. I termini:** quando si parte, i tempi, cosa serve dal cliente, i suoi dati restano suoi, fino a quando vale la proposta.
   - **In fondo:** la firma con il nome dell'utente.

   Chiedi: «Ti torna? Cosa cambi?». Correggi finché l'utente non dice «approvata».

4. **Controllo prima di salvare.** Rileggi la bozza approvata e verifica:
   - ogni numero e ogni fatto si trova nelle fonti;
   - nessuna cifra o condizione che l'utente non abbia deciso;
   - nessuna parola tecnica, inglese o da ufficio acquisti;
   - nessuna ipotesi interna, nessun giudizio su persone o concorrenti;
   - le promesse fatte in call sono mantenute (scadenza, forma, «niente paroloni», da dove si parte).

   Riporta il controllo in tre righe.

5. **Proposta di salvataggio.** Elenca i file e aspetta il sì:
   - `reports/AAAA-MM-GG - proposta.md` nella cartella del cliente, con la data di oggi e il blocco iniziale
     ```
     ---
     tipo: report
     progetto: Nome azienda
     data: AAAA-MM-GG
     aggiornato: AAAA-MM-GG
     ---
     ```
     Se il file esiste già, chiedi prima di sostituirlo;
   - nella mappa del progetto, il link alla proposta (sezione «Documenti prodotti», da creare se non c'è);
   - nel diario della settimana (`attivita/AAAA-Www.md`), un paragrafo sotto la data di oggi, e `Stato corrente` aggiornato: proposta pronta, che l'utente rilegge e manda;
   - in `MEMORY.md`, solo le decisioni prese dall'utente in questo passaggio (priorità, prezzo, forma di pagamento), con data, motivo e fonte. Aggiorna la data in cima ai file che tocchi.

6. **Salva e verifica**, dopo il sì. Collegamenti con `[[percorso/nome|testo]]`, solo verso note che esistono. Controlla che ogni collegamento porti a una nota vera. Poi riassumi in tre righe cosa hai salvato e dove, e come verificarlo («apri la mappa del progetto: se vedi la proposta fra i documenti prodotti, ha funzionato»). Ricorda che la proposta la rilegge e la manda l'utente.
