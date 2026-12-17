# QuickSketch - Traccia
Si vuole realizzare QUICKSKETCH, una piattaforma web ispirata al celebre gioco da tavolo Pictionary,
in cui gli utenti registrati possono creare nuovi sketch scegliendo una parola da un insieme
predefinito e rappresentandola attraverso un disegno realizzato su una canvas integrata. La fase di
disegno avviene con un tempo limitato, così da rendere l’esperienza più dinamica e spontanea. Il
sistema dovrà registrare autore, parola scelta, disegno e data di creazione dello sketch. Ogni sketch
pubblicato diventa un contenuto visibile agli altri utenti della piattaforma, che potranno provare a
indovinare la parola associata inserendo fino a 10 tentativi testuali. Se la parola non viene indovinata
in 10 tentativi, l’utente “perde”, visualizza la soluzione corretta, e non potrà più provare ad
indovinare quello sketch.
Tutti gli utenti, anche quelli non registrati, potranno esplorare la raccolta degli sketch. Gli utenti
autenticati, invece, potranno partecipare attivamente provando a indovinare i disegni pubblicati
dagli altri, o creando dei disegni a loro volta. La piattaforma dovrà inoltre mostrare una classifica dei
migliori disegnatori, basata sulla percentuale di sketch indovinati correttamente dagli utenti, e una
classifica dei migliori giocatori, calcolata in base al numero di parole indovinate. Ogni utente, inoltre,
potrà visualizzare le proprie statistiche dettagliate (e.g.: numero di disegni prodotti, numero di
parole indovinate, numero di tentativi utilizzati per indovinare, numero di parole non indovinate).

# Istruzioni per l'esecuzione del software
## Prerequisiti

La macchina sulla quale si vuole avviare il software deve avere un versione recente di Node.js (e di conseguente `npm` per la gestione delle dipendenze), la versione utilizzata durante lo sviluppo è la v24.24.0.  

<i>N.B.: Per l'installazione su una macchina con Windows si consiglia l'uso del package manager *Chocolatey*.</i>

### Windows
```
# Download and install Chocolatey:
powershell -c "irm https://community.chocolatey.org/install.ps1|iex"

# Download and install Node.js:
choco install nodejs --version="24.24.0"

# Verify the Node.js version:
node -v # Should print "v24.24.0".

# Verify npm version:
npm -v # Should print "11.21.3".
```

### Linux
```
# Download and install nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | bash

# in lieu of restarting the shell
\. "$HOME/.nvm/nvm.sh"

# Download and install Node.js:
nvm install 24

# Verify the Node.js version:
node -v # Should print "v24.24.0".

# Verify npm version:
npm -v # Should print "11.21.3".
```

<i>N.B.: Tutte le istruzioni sono prese direttamente dal sito ufficiale di [Node.js](https://nodejs.org/en/download).</i>

## Installare le dipendenze

Prima di avviare il software è necessario installare tutte le dipendenze, questo procedimento viene di molto semplificato grazie a un singolo comando di `npm`.  
Basta aprire il terminale all'interno sia della cartella `/backend` che `/frontend` e usare il comando `npm ci`.

## Popolare il file `.env`

All'interno della cartella `/backend` è presente un file `.env.example`, è importante rinominarlo in `.env` per farlo riconoscere dal software.  
Avviare il backend senza aver impostato sia `JWT_SECRET` che `DRAWING_SECRET` comporterà degli errori più avanti (autenticazione e logica degli sketch non funzionante), per questo c'è bisogno di inserire dei valori.  
Sono vivamente consigliate stringhe di 128 bit, ma una lunghezza qualsiasi andrà bene.

## Avviare il software

Per avviare il software bisogna avere due terminali distinti contemporaneamente, uno per il frontend e uno per il backend.

Per avviare sia backend che frontend il comando è lo stesso, `npm run start`. La cosa importante è che il comando venga eseguito in ognuno dei terminali, uno per il backend e uno per il frontend.

Congratulazioni! Il software ora è avviato sulla macchina, buon divertimento!

# Suite di test

È resa disponibile una suite di dieci test e2e il cui scopo è quello di testare le funzionalità più importanti, come accesso, registrazione, creazione di uno sketch e così via.  
Ogni test viene eseguito su tre engine diversi, Chrome e Firefox per quanto riguarda l'esperienza desktop e Chrome per quanto riguarda l'esperienza mobile. In questo modo è certo che tutte le funzionalità siano funzionanti al 100% indipendentemente dal dispositivo.

## Avviare i test

Per avviare la suite di test bisogna avere un terminale aperto che punta alla cartella `/frontend` e usare il comando `npm run test`.  
Alla fine dell'esecuzione verrà generato un report (un file `.html`) consultabile sia dal link del terminale e sia presente nella cartella `/frontend/playwright-reports`.