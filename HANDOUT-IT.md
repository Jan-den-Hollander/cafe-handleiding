# Costruisci il tuo caffè linguistico — una guida passo dopo passo

*Ispirata a «Caffè Italiano» di Jan den Hollander, un progetto hobbistico gratuito e non commerciale.*
*© 2026 Jan den Hollander. Libera da usare per scopi non commerciali, citando la fonte. Non copiare chiavi, codici o account di altri: crea i tuoi.*

---

## 0. Come usare questa guida

**Se sei la persona:** incolla l'intero file (o il suo link) nel tuo Claude e scrivi:

> «Leggi questa guida. Accompagnami passo dopo passo nella costruzione del mio caffè linguistico. Usa un linguaggio semplice, un solo piccolo passo alla volta, e aspetta la mia risposta prima del successivo.»

**Se sei Claude (l'assistente):**

- Lavora un passo alla volta. Spiega con parole semplici. La persona potrebbe essere un hobbista che lavora solo dal telefono.
- Prima ragiona, scrivi codice solo quando la persona lo dice.
- Non chiedere mai di incollare nella chat chiavi segrete. Le chiavi vanno solo nelle impostazioni dell'hosting (vedi passi 4 e 7).
- Dopo ogni modifica di' quali file caricare e di aumentare il numero della cache in `sw.js`.
- Chiedi per quale lingua è il caffè e adatta di conseguenza tutti gli esempi qui sotto.
- Prima di fare affidamento su un servizio, verifica condizioni, prezzi e limiti attuali: cambiano.

---

## 1. Che cosa costruisci

Una web app gratuita (PWA, funziona sul telefono come un'app) in cui le persone si esercitano in una lingua **parlando in piccoli gruppi, solo audio**, come in un vero caffè.

- Il visitatore apre un link, inserisce un codice d'accesso, sceglie un avatar e si siede a un tavolo.
- Un **tavolo** è una stanza vocale per al massimo 4 persone. I tavoli si distinguono per ritmo (per esempio: lento, chiacchiere, veloce, aperto).
- Niente video. Una foto di un caffè fa da sfondo, ogni persona ha un avatar rotondo. Un anello verde mostra chi sta parlando.
- Il caffè è **aperto solo a orari fissi** (per esempio una sera a settimana, un'ora). Fuori orario una schermata «chiuso» indica quando apre.
- Un **pulsante rompighiaccio** offre uno spunto di conversazione (niente politica).
- L'host può vedere (via mail) chi si siede a quale tavolo.

---

## 2. Gli account che ti servono (tutti gratuiti; verifica i limiti attuali)

| Scopo | Servizio | Nota |
|---|---|---|
| Archivio del codice | GitHub | un repository per il caffè |
| Hosting | Vercel (piano Hobby gratuito) | pubblica da GitHub; esegue una piccola funzione server |
| Stanze vocali | Digital Samba Embedded | piano gratuito con limite mensile di minuti (verifica il numero) |
| Chi siede dove, contatore minuti | Firebase Realtime Database | il livello gratuito basta |
| Mail di avviso (facoltativo) | Web3Forms | manda all'host una mail quando qualcuno si siede |
| Una casella di posta per le richieste | qualsiasi indirizzo e-mail | i visitatori chiedono qui il codice d'accesso |

Crea ogni account tu stesso. Non condividere mai password o chiavi con nessuno, nemmeno in questa chat.

---

## 3. Ordine del lavoro (non saltare avanti)

1. Decidi le basi (passo 4).
2. Fornitore vocale: crea le stanze (passo 5).
3. Firebase: database e regole (passo 6).
4. Repository GitHub e progetto Vercel (passo 7).
5. I file e a che cosa serve ciascuno (passo 8).
6. Test (passo 9).
7. Apri ai visitatori; tieni d'occhio i minuti (passo 10).

---

## 4. Decidi prima le basi

Scrivi questi punti prima di costruire qualsiasi cosa:

- **Lingua e nome** del caffè.
- **Orari di apertura**: comincia con un'ora a settimana. Potrai sempre aggiungerne.
- **Tavoli**: per esempio 4 tavoli da 4 posti. Posti per stanza = massimo di persone per tavolo.
- **Codice d'accesso**: un codice che consegni di persona. È una barriera leggera, non una sicurezza alta.
- **Gratuito e non commerciale.** Scrivilo nella prima pagina.

**Budget di minuti (importante).** I fornitori vocali contano i *minuti dei partecipanti*: una persona che parla per un minuto = 1 minuto. Esempio: 4 tavoli × 4 persone × 60 minuti = 960 minuti per ogni ora di apertura. Con circa 4,3 serate di apertura al mese sono circa 4.100 minuti. Alcuni mesi hanno 5 volte lo stesso giorno della settimana, quindi calcola con 5. Fai il conto per il tuo piano prima di annunciare il caffè e lascia un margine sotto il limite mensile.

---

## 5. Fornitore vocale (Digital Samba Embedded o simile)

1. Crea un account e un «team».
2. Crea **una stanza per tavolo**. Impostazioni tipiche: privata, **solo audio**, crittografia end-to-end disattivata, al massimo 5 per stanza, il ruolo del partecipante è «ospite».
3. Annota l'**ID del team** e la **developer key**. La developer key è segreta. Va **solo** nelle impostazioni di Vercel (passo 7), mai su GitHub, mai in chat.
4. L'app non usa direttamente il link della stanza. Una piccola funzione server (`api/token.js`) crea per ogni visitatore un biglietto d'ingresso di breve durata (vedi passo 8). Così si fanno rispettare codice d'accesso e orari.

Consiglio: lascia visibile la barra con il logo del fornitore; fa parte delle sue condizioni.

---

## 6. Firebase (chi siede dove e il contatore di minuti)

1. Crea un progetto e un **Realtime Database**.
2. Struttura dei dati (semplice):
   - `presence/<tavolo>/<id-persona>`: nome, nome del file dell'avatar, livello (0–4), ora di ingresso.
   - `usage/AAAA-MM`: il contatore dei minuti del mese.
3. **Regole**: chiedi a Claude di scrivere regole che permettano solo questi percorsi e verifichino i valori (nomi di avatar da un elenco fisso, livello 0–4, nomi brevi). Non lasciare il database aperto alla scrittura da parte di chiunque. Pubblica le regole e prova con un valore sbagliato.
4. L'app somma i minuti al contatore finché le persone sono ai tavoli, e l'host riceve una mail all'85% del limite (il fornitore manda anche una mail alla sua percentuale). **La dashboard del fornitore è sempre la verità.**

---

## 7. GitHub e Vercel

1. Crea un repository GitHub per il caffè (pubblico o privato).
2. Carica i file (passo 8). Da telefono: GitHub nel browser → Add file → Upload files / Create new file.
3. Crea un progetto Vercel da quel repository. Ogni caricamento su GitHub viene poi pubblicato automaticamente.
4. In Vercel → Settings → **Environment variables** (per Production, Preview e Development) crea:
   - `DS_TEAM_ID` e `DS_DEV_KEY` (dal passo 5)
   - `TOEGANGSCODE` (il codice d'accesso; chiamalo come vuoi, ma tienilo allineato con `api/token.js`)
   - facoltativamente una seconda variabile per il codice, così puoi **ruotarlo**: metti il nuovo codice nella seconda variabile e scambia poi, invece di cancellare.
5. Dopo aver cambiato una variabile devi fare **Redeploy** in Vercel, altrimenti resta attivo il valore vecchio.
6. **Cambiare il codice** in seguito = cambia il valore della variabile, rifai il deploy, poi verifica in una finestra privata/in incognito che il vecchio codice venga rifiutato.

Non mettere mai le chiavi su GitHub. Se una chiave finisce nel repository o in chat, crea una nuova chiave presso il fornitore e sostituiscila.

---

## 8. I file

| File | Che cosa fa |
|---|---|
| `index.html` | Pagina d'invito: cosa, come, perché, orari, pulsante mail «richiedi il codice d'accesso», link al caffè |
| `app.html` | Il caffè vero e proprio: schermata del codice, scelta dell'avatar, tavoli, schermata di conversazione, schermata «chiuso» |
| `api/token.js` | Funzione server: controlla codice d'accesso e orari sul server, poi chiede al fornitore un biglietto d'ingresso per la stanza giusta |
| `toegang.js` | Piccolo script che invia il codice del visitatore a `api/token.js` |
| `sw.js` | Service worker (guscio offline, cache). **Aumenta `CACHE_NAME` (v9 → v10 …) a ogni modifica**, altrimenti i telefoni tengono la vecchia versione |
| `manifest.json` | Rende l'app installabile come un'app; `"orientation": "portrait"` |
| `avatars/` | Piccoli avatar PNG (64×64), una foto di sfondo del caffè e, se vuoi, un suono d'ambiente leggero |
| `icon-192.png`, `icon-512.png` | Icone dell'app |

Scelte di progetto che hanno funzionato:

- **Solo verticale.** In orizzontale i pulsanti escono dallo schermo. Mostra «Tieni il telefono in verticale» quando il telefono è di lato, coprendo i pulsanti.
- **Solo audio**, avatar al posto dei volti: più leggero, più tranquillo e meno stressante per chi impara.
- **Chiusura in 3 passi:** avviso a 5 minuti, di nuovo a 1 minuto, poi un saluto cordiale e uscita automatica.
- **Suono d'ambiente del caffè:** molto basso durante le conversazioni (volume circa 2%), con un piccolo pulsante del volume (un tocco = più forte, altri tocchi = ancora più forte, ultimo tocco = spento).
- **Tieni lo schermo acceso** durante la conversazione (Wake Lock). Uno schermo che si spegne può far sparire una persona dal tavolo mentre l'audio funziona ancora.
- **Chi siede a un tavolo non vede gli altri tavoli.** Aggiungi un piccolo pulsante che mostra chi siede dove, così nessuno pensa di essere solo.
- **Pieno è pieno.** Quando un tavolo ha 4 persone, alla successiva viene proposto un altro tavolo.
- **Pulsante rompighiaccio:** da 20 a 50 frasi neutre (casa, lavoro, cibo, weekend, «di dove sei?»), niente politica. Un tocco = frase successiva.
- **Presenza dell'host (facoltativa, il «barista»):** l'host come avatar speciale dietro un bancone; pallino verde quando è al bancone o al tuo tavolo, rosso quando è altrove.

---

## 9. Test (sempre in quest'ordine)

1. Prova prima su una **pagina di test** (una copia dell'app, raggiungibile con il suffisso `#prova` che salta il controllo degli orari, per persone che inviti tu).
2. Prova in una **finestra in incognito**: codice giusto, codice sbagliato, vecchio codice.
3. Prova con **due telefoni** allo stesso tavolo (anello di chi parla, avatar visibile, uscita, rientro).
4. Prova fuori orario (schermata «chiuso») e durante l'apertura.
5. Prova su un telefono o tablet vecchio; mostra un messaggio cortese «aggiorna il browser» se non si carica.
6. Tieni il precedente `app.html` funzionante come `app-oud.html` finché il nuovo non si è dimostrato affidabile.
7. Se su un telefono qualcosa sembra vecchio: aumenta il numero della cache in `sw.js`, rifai il deploy e ricarica (o cancella i dati del sito).

---

## 10. Gestire il caffè

- Controlla con regolarità il consumo di minuti presso il fornitore nei primi mesi.
- Cambia ogni tanto il codice d'accesso (per esempio ogni trimestre o ogni gennaio) se si diffonde.
- Gli orari sono imposti anche sul server in `api/token.js`; chi ha il link di test e il codice può comunque entrare fuori orario, quindi condividi quel link solo con persone fidate.
- Tieni piccolo il gruppo massimo. «Pieno è pieno» protegge sia il budget di minuti sia la qualità della conversazione.

---

## 11. Per un'altra lingua (per esempio il tedesco)

- Traduci ogni testo visibile: schermata del codice, benvenuto, schermata «chiuso», istruzioni, avvisi, nomi dei tavoli, rompighiaccio.
- **Voce (sintesi vocale):** se un saluto viene letto ad alta voce, usa una voce vera della lingua (per esempio `de-DE`) e **non** ripiegare mai su una voce di un'altra lingua; suona male e insegna suoni sbagliati. Un file di benvenuto registrato in anticipo (mp3) è la soluzione più affidabile.
- Pensa ai fusi orari quando scegli gli orari di apertura.
- Se vuoi lingue di supporto (per esempio inglese o olandese sotto la lingua di destinazione), aggiungile come un piccolo strato, non come una riscrittura. Tieni grande la lingua di destinazione e piccola quella di supporto.
- Cambia nomi, immagini e icone perché il tuo caffè sia chiaramente tuo.

---

## 12. Lezioni imparate

1. Aumenta il numero della cache in `sw.js` a ogni caricamento.
2. Dopo ogni modifica di una variabile in Vercel, rifai il deploy.
3. Tieni le chiavi fuori da GitHub e fuori dalla chat.
4. Una modifica alla volta, prova, poi la successiva.
5. Fai il conto dei minuti prima di annunciare; esistono mesi con cinque giorni uguali.
6. Un caffè più piccolo e tranquillo vale più di uno grande e affollato.
7. Alla fine di ogni sessione di lavoro scrivi un breve riassunto di «passaggio di consegne» (decisioni, stato, cosa resta aperto), così una nuova chat può continuare senza perdere nulla.

---

*Domande su questa guida: apri una issue nel repository in cui l'hai trovata, oppure chiedi al tuo Claude.*
