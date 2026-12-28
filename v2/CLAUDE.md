# Siamo Tutti Europei — versione 2 (28 dicembre 2026)

Nuova versione in una cartella separata (`v2/`). La versione 1, nella cartella superiore, non è stata toccata.
Gioco ideato da Nuccio; realizzazione tecnica con Claude.

## Che cosa cambia
- **Tabellone = vera carta d'Europa** su `<canvas>`: le stesse 75 caselle, nello stesso ordine, alle coordinate reali. I camion viaggiano sulle strade e in mare salgono sul traghetto. La carta segue il camion; si trascina, si ingrandisce, si tocca.
- **Niente più alternanza tabellone/pannello**: carta a sinistra, comandi a destra (sul telefono sopra e sotto).
- **Striscia delle prossime tappe** e numeri 1-6 sulla carta; il contratto dice dove caricare e quanto manca.
- **Dado Doganale visibile**, con il cartello di confine (blu con le stelle per i Paesi UE, bianco per Svizzera e Norvegia).
- **Passaporto** con 15 timbri e **60 cartoline** (una curiosità per città): ricordi, NON danno punti.
- **Esplora e impara**: carta libera, scheda dei Paesi, quiz da 5 domande senza tempo; con 4 su 5 il Paese si colora (localStorage `steV2Conquiste`).
- **Opzioni**: durata (1, 2 o 3 contratti), tempo per rispondere (30 s, 60 s, senza limite), caratteri grandi, lettura ad alta voce, animazioni veloci.
- **Dopo un errore** la risposta giusta resta finché si preme "Continua" (ripiego automatico dopo 25 s).
- **Finale** con podio, ripasso delle domande sbagliate e attestati stampabili.
- **A distanza**: invito con QR, WhatsApp e link `?codice=EU1234`. PeerJS è incorporato: non dipende più da unpkg (serve ancora il broker pubblico di PeerJS). Prefisso `ste2026v2-`: le due versioni non si mescolano.

## Regole
Invariate. Predefiniti: 3 contratti, 30 secondi. Punti, dogana, Momento, Jolly, imprevisti come nella versione 1.
Durata simulata con 3 giocatori: 1 contratto circa 45 turni, 2 circa 100, 3 circa 160.

## Difetti della v1 corretti qui
- Il diario riscriveva o perdeva le voci vecchie (consegne, contratti): ora ogni voce si fissa subito nelle 5 lingue (`log`).
- A distanza l'organizzatore poteva agire per l'ospite in "ruba" e "scambia": ora c'è `guardia()`.
- L'ospite non riusciva a chiudere la finestra Regole: ora le finestre locali usano `#foglio`, separato da `#overlay`.
- I nomi dei giocatori vengono ripuliti (`pulisci`).
- Le domande già uscite restano segnate anche dopo aver ripreso la partita.
- Domanda sui Paesi Bassi: "gran parte" sotto il livello del mare → "circa un quarto" (in 5 lingue).

## Com'è fatto `index.html` (un solo file, nessuna dipendenza esterna)
Ordine: stile → pagina → PeerJS e qrcode-generator → `MAPPA` → domande e traduzioni (v1) → `CARTOLINE`, `PAESI` → motore → regole → `Carta` → gioco a distanza → avvio.
- `MAPPA`: contorni Natural Earth (pubblico dominio), proiezione conica conforme. `xy` = posizione delle caselle, `tr` = tratti (`m:1` in nave).
- `Carta.modo('menu'|'gioco'|'esplora')`, `Carta.segui()`, `Carta.europa()`.
- Frasi nuove: `tr(it,en,de,pl,lv)` a 5 argomenti. Cartoline: array nello stesso ordine.
- Specchio per gli ospiti: `REGIONI_MIRROR` per i pannelli; la carta riceve solo lo stato (`statoGiocatori`) e ogni schermo la disegna da sé.
- Pulsanti che agiscono solo in locale: classe `loc`, oppure dentro `#mappa`, `#barra`, `#foglio`, `#chatBox`.
- Salvataggi: `steV2Partita`, `steV2Opzioni`, `steV2Conquiste`, `steV2Lingua`.

## Collaudo del 28/12/2026
Partite complete giocate da un robot in it, en, de, pl, lv (da 1 a 6 giocatori): zero errori. Salvataggio/ripresa, tempo scaduto, scambio, consegna, tastiera, telefono 390 px. Gioco a distanza: partita, caduta e rientro, finale con collegamento simulato; ingresso dal link, turno, dado e chat anche con il collegamento VERO (PeerJS) tra due schede dello stesso PC. Resta da provare tra due dispositivi diversi.
Le traduzioni nuove in tedesco, polacco e lettone andrebbero rilette da un madrelingua.

## Online
https://pxh2407.github.io/siamotuttieuropei/v2/ (pubblicata il 28/12/2026 dalla pagina di caricamento di github.com). La v1 resta all'indirizzo di sempre.
Le emoji recenti (es. il ceppo di legno, Unicode 13) non si vedono su Windows 10: per il Legname si usa l'abete.

## Aggiornamento del 28/12/2026 (pomeriggio)
Rimesso nella barra il pulsante "↺ Nuova partita" della v1, che era stato sostituito da "🏠 Menu". Nuova partita = conferma, cancella la partita in corso e riapre la scelta dei giocatori (`?nuova=1`). Menu = torna alla schermata iniziale lasciando la partita salvata. Sul telefono i pulsanti della barra mostrano solo l'icona. L'ospite a distanza non vede "Nuova partita", come nella v1.
