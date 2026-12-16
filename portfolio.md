---
name: Concorso Fotografico
tagline: Un sito PHP completo, dall'iscrizione alla classifica
description: Sito in PHP e MySQL senza framework per un concorso fotografico, dall'iscrizione alla classifica in PDF. Registrazione con verifica email, upload, voti, moderazione e mappa, 7.300 righe e 13 tabelle con trigger.
highlight: 7.300 righe · 13 tabelle · PDF generato
stack:
  linguaggi: [PHP, JavaScript]
  database: [MySQL]
types: [fullstack, backend, frontend]
priority: 3
status: finished
start_date: 2021-05
end_date: 2021-06
---

Il progetto più completo che ho scritto in PHP: un sito che va dall'iscrizione alla classifica, con autenticazione, upload, voti, mappa e PDF.

## Contesto

Progetto scolastico dell'anno 2020-2021: gestire un concorso fotografico interno all'istituto. Serviva un sito dove le persone si iscrivono, caricano le proprie foto, votano quelle degli altri, e alla fine esce una classifica.

Il vincolo era il linguaggio: PHP e MySQL, senza framework. È il progetto con cui ho imparato a fare l'autenticazione a mano, i cookie, le query parametrizzate e la generazione di un PDF.

## Il mio ruolo

Progetto interamente mio, dallo schema del database al PDF: tutte le pagine, le classi, l'autenticazione, l'upload delle immagini, la mappa e il pannello di amministrazione.

## Screenshot

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/TechAle/scuola/master/docs/screenshots/gallery.jpg" alt="Foto in gara con voti, media e posizione sulla mappa" width="430"></td>
    <td><img src="https://raw.githubusercontent.com/TechAle/scuola/master/docs/screenshots/admin.jpg" alt="Pannello di amministrazione con membri e foto segnalate" width="430"></td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/TechAle/scuola/master/docs/screenshots/classifica.jpg" alt="Classifica esportata in PDF" width="430"></td>
    <td><img src="https://raw.githubusercontent.com/TechAle/scuola/master/docs/screenshots/login.jpg" alt="Pagina di login" width="430"></td>
  </tr>
</table>

## Il progetto in numeri

- **7.300 righe di PHP** scritte a mano, senza contare le librerie incluse.
- **18 pagine** e **6 classi** (`DBController`, `Auth`, `Member`, `Util`, validazione del cookie, invio email).
- **13 tabelle** nel database, con **7 trigger** di log e una colonna generata per la media.
- **Un export PDF** della classifica, generato dal server con TCPDF.

## Cosa fa

- **Registrazione con verifica**: dopo l'iscrizione arriva una mail con un token, che va inserito al primo accesso. Senza verifica non si entra.
- **Login e "ricordami"**: sessione PHP, più un cookie a lunga scadenza gestito con la tecnica del selettore e del validatore, entrambi salvati come hash nel database.
- **Foto**: caricamento con descrizione, modifica, cancellazione e segnalazione; le foto segnalate finiscono nel pannello di amministrazione.
- **Voti e commenti**: un voto per utente per foto, con media calcolata dal database; commenti sotto ogni immagine.
- **Mappa**: ogni foto salvata con latitudine e longitudine compare su una mappa Leaflet, con il suo popup.
- **Ricerca**: filtro per autore e descrizione sulle foto in gara.
- **Messaggi**: scambio di messaggi tra utenti iscritti.
- **Amministrazione**: elenco membri, foto segnalate, votazioni, blocco di un utente per 24 ore, stampa della classifica.
- **Classifica in PDF**: le prime foto per media, con autore, immagine del profilo e nome del file, generate con TCPDF.

## Architettura

PHP procedurale nelle pagine, con quattro classi che fanno il lavoro vero: `DBController` per la connessione e le query, `Auth` per i token di sessione, `Member` per utenti, foto, voti e commenti, `Util` per redirect e funzioni comuni. Le credenziali stanno in un `config.ini`, e le librerie di terze parti sono incluse nel progetto (PHPMailer per le email, TCPDF per i PDF, Bootstrap e jQuery per l'interfaccia).

Il database ha tredici tabelle, e due scelte meritano una riga: la media dei voti è una **colonna generata** calcolata dal database, e ogni tabella di log ha un **trigger** che registra l'operazione nel momento in cui avviene. Il blocco di 24 ore non è un cron: è un **evento MySQL** programmato alla scadenza, che riattiva l'utente da solo.

## Perché è interessante

**L'autenticazione fatta a mano, e fatta bene.** Password con `password_hash`, token di verifica, cookie "ricordami" con selettore e validatore separati e hashati, controllo della scadenza. È la parte dove si sbaglia di più, e averla scritta senza framework significa averla capita.

**Il database che lavora.** Media come colonna generata, log scritti da trigger, blocco temporaneo come evento schedulato: tre cose che di solito si fanno nel codice, spostate dove il database le fa meglio. È la decisione che mi ha insegnato più di tutte.

**Un ciclo completo**: iscrizione, verifica via email, caricamento, voto, moderazione, classifica in PDF. Non è una pagina di prova, è un flusso che va dall'inizio alla fine.

## L'autenticazione, in dettaglio

È la parte che ho curato di più, perché è quella dove si sbaglia senza accorgersene.

- **Password**: salvate con `password_hash` e verificate con `password_verify`. Nel database non c'è mai la password, solo l'hash.
- **Verifica dell'email**: alla registrazione viene generato un token, inviato per mail con PHPMailer; senza quel token il primo accesso non passa.
- **Ricordami**: il cookie non contiene l'utente, ma una coppia di valori casuali, selettore e validatore, salvati nel database come hash e verificati entrambi a ogni accesso. Il selettore trova la riga, il validatore dimostra che il cookie è quello giusto, e la scadenza è controllata a parte.
- **Sessione**: oltre al cookie, la sessione PHP tiene l'identità dell'utente, e il logout la distrugge.

## Scelte tecniche

- **Query parametrizzate**: le operazioni con dati dell'utente passano da prepared statement, quindi i valori non finiscono mai nel testo della query.
- **Selettore e validatore per il cookie**: due valori casuali, salvati come hash, entrambi verificati a ogni accesso. Rubare il cookie non basta per entrare.
- **Log nel database invece che nel codice**: i trigger registrano voto, commento, caricamento, modifica, segnalazione, messaggio ed eliminazione, e nessuna pagina può dimenticarsi di scrivere la riga di log.
- **PDF generato dal server**: la classifica non è una pagina stampata dal browser, è un documento costruito con TCPDF, con le immagini incorporate.
- **Niente framework**: PHP e MySQL nudi, perché il progetto serviva a imparare il linguaggio.

## Stato e limiti

Progetto scolastico, concluso e valutato: funziona dall'iscrizione alla classifica.

I limiti, guardandolo oggi: le credenziali SMTP e del database stanno in chiaro in un file di configurazione dentro il repository, e oggi userei variabili d'ambiente; alcune query del pannello di amministrazione sono costruite concatenando valori invece di usare i prepared statement; le pagine sono lunghe, con logica e HTML nello stesso file, e le separerei; e non ci sono test automatici.
