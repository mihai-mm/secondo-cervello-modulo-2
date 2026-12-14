# Skill pronte

Qui trovi le skill del Modulo 2 già fatte. Sono la **rete di sicurezza**: servono se ti blocchi durante una guida, o se vuoi averle subito.

**La strada consigliata resta costruirle con la guida.** Una skill che hai approvato tu, un esempio dopo l'altro, ti somiglia di più e la capisci meglio. Quella pronta è un buon punto di partenza, ma non è la tua.

## Cosa c'è

- **`recap-discovery/`**: dalla trascrizione di una call commerciale con un potenziale cliente, un'analisi in sei punti (chi è, i suoi problemi, cosa vuole ottenere, cosa gli hai promesso, i prossimi passi, la lettura del commerciale) e, dopo il tuo sì, la cartella del cliente nel vault. È la skill che vedi costruire nei video.
- **`crea-proposta/`**: dal recap della call di scoperta, la proposta per il cliente in sei sezioni, scritta con il tuo tono. Priorità, prezzo e tempi li decidi tu: la skill te li chiede, uno alla volta. Viene dopo `recap-discovery`.
- **`recap-call/`**: dalla trascrizione di una call con un cliente o un collaboratore, un recap a sei parti, la lista di chi fa cosa con le scadenze, e il controllo delle decisioni già prese (legge il `MEMORY.md` del cliente, senza mai scriverci). La guida per costruirla da te è «Crea la tua skill recap-call».

## Come si installa

1. Apri il tuo vault e vai nella cartella `.claude/skills/`. Se non la vedi, è normale: le cartelle che iniziano con un punto sono nascoste. Nel Finder premi Cmd+Maiusc+punto per mostrarle.
2. Copia dentro la cartella della skill che vuoi (tutta, con il file `SKILL.md` dentro). Per esempio, per `recap-discovery` il risultato deve essere `.claude/skills/recap-discovery/SKILL.md`. Per averle tutte, copia le tre cartelle.
3. Apri una conversazione nuova nella cartella del vault e scrivi `/`: nel menu deve comparire il nome della skill, per esempio `/recap-discovery`. Se non compare, scrivi `/reload-skills`.

Se preferisci, chiedilo a Claude: «installa le skill di skill-pronte in .claude/skills/». Claude ti dice cosa scrive e dove, e aspetta il tuo sì. L'app può mostrarti una richiesta di permesso, perché `.claude/` è una cartella speciale: va consentita.

## Come si usano

- **`/recap-discovery`**: scrivilo e indica la trascrizione di una call commerciale (in `0-Inbox/`, oppure incollata in chat). Per provarla puoi usare «Trascrizione - Serramenti Furlan prima call» o «Trascrizione - Tipografia Moretti».
- **`/crea-proposta`**: dopo il recap, scrivilo con il nome del cliente. Se hai già fatto la scheda del tuo stile (`_claude/STYLE.md`), la proposta la usa; se no, prende il tono dalle tue battute nella call.
- **`/recap-call`**: scrivilo e indica la trascrizione di una call operativa. Per provarla puoi usare «Trascrizione - Birrificio Tre Pini».

Nessuna manda niente a nessuno. Ti chiedono prima di creare o salvare ogni file. `/recap-call` non scrive mai nel `MEMORY.md`; `/recap-discovery` e `/crea-proposta` ci scrivono solo le decisioni prese da te.
