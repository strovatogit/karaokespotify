# 🎤 Karaoke Spotify

[![Apri l'app](https://img.shields.io/badge/apri%20l'app-strovatogit.github.io%2Fkaraokespotify-1ed760?style=for-the-badge&logo=googlechrome&logoColor=white)](https://strovatogit.github.io/karaokespotify/)

![PWA](https://img.shields.io/badge/PWA-installabile-5a0fc8?logo=pwa&logoColor=white)
![Android](https://img.shields.io/badge/Android-supportato-3ddc84?logo=android&logoColor=white)
![iOS](https://img.shields.io/badge/iPhone%20%2F%20iPad-supportato-000000?logo=apple&logoColor=white)
![Nessuna dipendenza](https://img.shields.io/badge/dipendenze-nessuna-brightgreen)
![Licenza MIT](https://img.shields.io/badge/licenza-MIT-blue)

Web app (PWA) che mostra **in stile karaoke il testo sincronizzato** del brano che stai ascoltando su Spotify, con la **traduzione** sotto ogni riga, in italiano o in una delle oltre 130 lingue di Google Traduttore. Dall'app controlli anche la riproduzione: pausa, salti tra strofe e brani, playlist, ordine e dispositivo.

> 🇬🇧 **English:** *Karaoke Spotify* is a free, open-source **karaoke web app for Spotify**: it shows **real-time synced lyrics** (LRC, from LRCLIB) of the song currently playing on Spotify, with an **Italian translation** under each line, big full-screen text in portrait and landscape, and playback controls (play/pause, skip verse or track, playlists, Liked Songs, sort by title/artist, shuffle, Spotify Connect device picker). Installable **PWA** for Android and iPhone, single HTML file, no server, no build. [Jump to installation](#installazione).

**Indirizzo:** https://strovatogit.github.io/karaokespotify/

<p align="center">
  <img src="docs/02-karaoke-verticale-v3.png" width="260" alt="Testo karaoke in verticale">
  &nbsp;
  <img src="docs/03-karaoke-orizzontale-v3.png" width="520" alt="Testo karaoke in orizzontale">
</p>

> Gli screenshot usano dati di esempio: brani, testi e playlist sono inventati.

---

## Indice

- [Come funziona](#come-funziona)
- [Dipendenze](#dipendenze)
- [Installazione](#installazione)
- [Guida alle funzionalità](#guida-alle-funzionalità)
- [Limiti noti](#limiti-noti)
- [Struttura del progetto](#struttura-del-progetto)
- [Pubblicare un aggiornamento](#pubblicare-un-aggiornamento)
- [Privacy](#privacy)
- [Licenza e note legali](#licenza-e-note-legali)

---

## Come funziona

```
 Spotify (telefono, PC, casse)  ◄──── comandi: play, pausa, salti, playlist, dispositivo
          │
          │  brano in corso + posizione (lettura ogni 2–3 s)
          ▼
   ┌──────────────────────┐   testo sincronizzato (LRC)   ┌──────────┐
   │   Karaoke Spotify     │ ◄──────────────────────────── │  LRCLIB  │
   │   (questa web app)    │                                └──────────┘
   │                       │   traduzione in italiano       ┌──────────────────┐
   │                       │ ◄──────────────────────────── │ Google Translate │
   └──────────────────────┘                                └──────────────────┘
```

- **La musica la suona Spotify**, non l'app: telefono, PC, casse o qualsiasi dispositivo Spotify Connect.
- **Brano e posizione:** l'app li legge dalla Spotify Web API ogni 2–3 secondi. Nel frattempo calcola il tempo da sola, così le parole si colorano in modo fluido.
- **Testi:** arrivano da [LRCLIB](https://lrclib.net) in formato LRC, cioè con un timestamp per ogni riga.
- **Traduzione:** l'intero testo viene tradotto una volta sola, quando il brano cambia. Se il brano è già in italiano non compare nessuna traduzione.
- **Niente server:** l'app è un'unica pagina statica. Il login usa OAuth 2.0 con PKCE direttamente dal browser.

---

## Dipendenze

Il progetto **non ha dipendenze da installare**: niente npm, niente build, niente librerie esterne. È HTML, CSS e JavaScript in un solo file.

Servizi esterni usati:

| Servizio | A cosa serve | Requisiti |
|---|---|---|
| [Spotify Web API](https://developer.spotify.com/documentation/web-api) | Brano in corso, comandi di riproduzione, playlist, libreria, dispositivi | Un'app nella [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) e account **Premium** |
| [LRCLIB](https://lrclib.net) | Testi sincronizzati | Nessuno, è gratuito e non richiede chiavi |
| [lyrics.ovh](https://lyrics.ovh) | Testo semplice di riserva, quando LRCLIB non ha il brano | Nessuno |
| [Deezer API](https://developers.deezer.com/api) | Brani simili per la Radio (radio dell'artista) | Nessuno, senza chiave |
| [Last.fm API](https://www.last.fm/api) (facoltativa) | Radio basata sul singolo brano | Chiave di un account Last.fm Pro |
| Google Translate (endpoint pubblico `translate.googleapis.com`) | Traduzione nella lingua scelta | Nessuno. È un servizio gratuito **non ufficiale**, quindi può smettere di funzionare |
| Hosting statico in **HTTPS** (es. GitHub Pages) | Pubblicare l'app | Spotify accetta il ritorno dal login solo su `https://`, oppure su `http://127.0.0.1` per i test |

Permessi Spotify richiesti al login (scope):

| Scope | Uso |
|---|---|
| `user-read-currently-playing`, `user-read-playback-state` | Leggere brano, posizione, dispositivo e ordine casuale |
| `user-modify-playback-state` | Pausa, play, salti, ordine, cambio dispositivo |
| `playlist-read-private`, `playlist-read-collaborative` | Elenco playlist e relativi brani |
| `user-library-read` | "Brani che mi piacciono" |
| `user-library-modify` | Cuore: aggiungere o togliere un brano dai preferiti |
| `playlist-modify-private`, `playlist-modify-public` | Salvare la radio come playlist, eliminare playlist |

Browser supportati: Chrome su Android (consigliato, installabile a schermo intero), Safari su iPhone/iPad, Chrome, Edge e Firefox su PC.

---

## Installazione

### 1. Crea l'app su Spotify

1. Vai su **https://developer.spotify.com/dashboard** e accedi con il tuo account Spotify, che deve essere Premium.
2. Premi **Create app**, scegli un nome (es. *Karaoke*) e spunta **Web API**.
3. In **Redirect URIs** aggiungi l'indirizzo esatto dell'app, **con la barra finale**:
   ```
   https://strovatogit.github.io/karaokespotify/
   ```
   Per provarla sul PC aggiungi anche `http://127.0.0.1:8000/`.
4. In **User Management** aggiungi nome ed email Spotify di ogni persona che userà l'app, te compreso, fino a un **massimo di 5**.
   > Per chi si è iscritto a Spotify con "Accedi con Apple" e l'email nascosta, l'indirizzo da inserire è quello `…@privaterelay.appleid.com`. Si trova su spotify.com/account.
5. Copia il **Client ID** dalla pagina dell'app.

### 2. Pubblica l'app

L'app è già pubblicata su GitHub Pages da questo repository: *Settings → Pages → Deploy from a branch → `main` / root*.

Per pubblicarla altrove basta copiare i file della cartella principale (`index.html`, `manifest.webmanifest`, `sw.js`, le icone) su un qualsiasi hosting **HTTPS**. Ricorda poi di aggiungere il nuovo indirizzo alle Redirect URIs.

Per provarla in locale sul PC:

```bash
python -m http.server 8000
# poi apri http://127.0.0.1:8000  (non "localhost": Spotify non lo accetta)
```

### 3. Primo accesso

<img src="docs/01-configurazione-v3.png" width="260" align="right" alt="Schermata di configurazione">

1. Apri l'indirizzo dell'app.
2. La pagina mostra l'indirizzo esatto da usare come Redirect URI, con un pulsante per copiarlo.
3. Incolla il **Client ID** e premi **Accedi con Spotify**.
4. Autorizza l'app: ritorni alla schermata del karaoke.

Il pulsante **Prova la demo** mostra come funziona la visualizzazione senza collegarsi a Spotify.

<br clear="right">

### 4. Installala come app

- **Android (Chrome):** premi **Installa l'app** nella pagina iniziale o nelle impostazioni, oppure dal menu ⋮ di Chrome scegli *Installa app*. Si apre senza barra degli indirizzi, con la sua icona. La barra di stato del telefono resta visibile e sparisce solo nella modalità karaoke, che va a schermo intero.
- **iPhone/iPad (Safari):** pulsante Condividi → **Aggiungi alla schermata Home**.

Gli **aggiornamenti arrivano da soli**. Quando c'è una versione nuova l'app si ricarica e mostra "App aggiornata alla versione …". La versione installata si legge in fondo alle impostazioni.

---

## Guida alle funzionalità

### Testo karaoke

<img src="docs/02-karaoke-verticale-v3.png" width="240" align="right" alt="Karaoke in verticale">

- **Riga corrente:** è al centro, **grande quanto possibile**. Le parole si colorano di verde mentre vengono cantate.
- **Traduzione:** sotto la riga, in corsivo, nella lingua scelta nelle impostazioni.
- **Righe vicine:** in grigio, sopra la precedente e sotto la successiva.
- **Orientamento:** in orizzontale la riga corrente occupa quasi tutto lo schermo.
- **Sezioni strumentali:** al posto del testo compare **♪**.
- **Testo senza tempi:** se un brano ha solo il testo semplice, l'app lo mostra tutto da scorrere.
- **Due modi di vedere il testo:** testo completo con le barre (modalità normale) oppure riga per riga a tutto schermo (modalità karaoke). Vedi [Modalità normale e modalità karaoke](#modalità-normale-e-modalità-karaoke).
- **Schermo sempre acceso:** lo schermo non si spegne mentre l'app è aperta.

<br clear="right">

### Gesti sul testo

| Gesto | Effetto |
|---|---|
| **Tocco** sulla riga grigia sopra o sotto | Il brano salta a quella riga |
| **Scorrimento** verso l'alto o verso il basso | Strofa successiva o precedente (sul PC: rotella del mouse) |
| **Scorrimento** a sinistra o a destra | Riga successiva o precedente |
| **Pizzico** con due dita | Allarghi per ingrandire il testo, stringi per rimpicciolirlo (da 1/10 a Max) |
| **Doppio tocco**, o tocco sul titolo in alto (modalità karaoke) | Torna alla modalità normale |

### Comandi

<img src="docs/04-comandi-v3.png" width="240" align="right" alt="Comandi">

**In alto**
- **Playlist in corso** (es. *Estate…*): toccala per scegliere un'altra playlist.
- **Cerca** (lente): cerca un brano in tutto il catalogo Spotify.
- **Elenco brani** (icona a lista).
- **Impostazioni** (icona a cursori).

**In basso**
- Titolo e artista del brano: se il testo è sincronizzato c'è l'icona verde 🎤 e **toccando il titolo** si entra nella modalità karaoke. A sinistra c'è il pulsante **📻 radio**, che crea la radio del brano in ascolto (vedi [Playlist](#playlist)). A destra c'è il **cuore** ♡ per aggiungerlo ai *Brani che mi piacciono* (diventa verde ♥ se c'è già; toccalo di nuovo per toglierlo). Se il brano è già in una delle **tue playlist**, al posto del cuore compare una **stella piena** ★: toccandola vedi in quali playlist si trova.
- Barra di avanzamento: toccala o trascinala per spostarti nel brano.
- Pulsanti, da sinistra: **⏮ brano**, **⏪ strofa**, **play/pausa**, **strofa ⏩**, **brano ⏭**.


**Strofe:** sono i blocchi di testo separati da una riga vuota. Se il testo non ne ha, l'app usa blocchi di 4 righe. Se la strofa è iniziata da più di 2 secondi, ⏪ torna al suo inizio.

<br clear="right">

### Modalità normale e modalità karaoke

<img src="docs/05-modalita-normale-v3.png" width="240" align="right" alt="Modalità normale">

**Modalità normale.** È quella di partenza.

- Le barre in alto e in basso sono sempre visibili.
- I testi sincronizzati si vedono interi da scorrere. La riga cantata è evidenziata in verde e resta al centro.
- Se scorri tu il testo, lo scorrimento automatico si ferma per qualche secondo. Toccando una riga il brano salta lì.

**Modalità karaoke.** Quando il testo è sincronizzato, accanto al titolo del brano (nella barra in basso) compare un'icona verde con il microfono; **tocca il titolo** per entrare.

- L'app va a schermo intero (sparisce anche la barra di stato del telefono): restano solo il testo sincronizzato riga per riga, il più grande possibile.
- In alto compaiono in piccolo titolo e autore del brano. In fondo una linea verde sottile mostra l'avanzamento.
- Gli scorrimenti e i tocchi sulle righe vicine continuano a funzionare.
- Per tornare alla modalità normale basta un **doppio tocco** sullo schermo, oppure un tocco sul **titolo in alto**.

La modalità scelta resta salvata.

<br clear="right">

### Playlist

<img src="docs/07-playlist-v3.png" width="240" align="right" alt="Scelta della playlist">

Tocca il nome della playlist in alto per vedere tutte le tue playlist, con ricerca. Toccandone una, parte subito su Spotify.

In cima restano sempre, in quest'ordine, **Radio del brano in ascolto**, **Discover Weekly** e **Brani che mi piacciono**. Le altre playlist sono in ordine alfabetico; il pulsante **A‑Z** in alto a destra passa all'ordine di Spotify e viceversa.

**Eliminare una playlist:** scorri il suo nome verso sinistra.

- **Scorrimento breve:** compare il pulsante rosso **Elimina**, da toccare.
- **Scorrimento fino in fondo:** parte subito l'eliminazione.
- In entrambi i casi un popup chiede conferma.
- Le tue playlist vengono eliminate. Quelle create da altri vengono solo tolte dalla tua libreria.

**Brani che mi piacciono** è sempre nell'elenco ed è la **playlist predefinita**. Se non sta suonando niente, play fa partire quelli.

In cima all'elenco ci sono anche:

- **📻 Radio del brano in ascolto:** toccandola si apre l'elenco dell'**ultima radio creata**. Se non ce n'è ancora una, al centro c'è il pulsante per crearla. Si crea anche con il pulsante 📻 a sinistra del titolo del brano. La radio è una coda di circa 30 brani simili a quello in ascolto, e parte senza interrompere il brano in corso.
  - I brani simili vengono dalla **radio dell'artista di [Deezer](https://developers.deezer.com/api)**: brani dell'artista e di artisti simili, massimo 3 per artista, in ordine sparso. Spotify non offre più i suoi consigli alle app nuove. Ogni brano viene poi cercato su Spotify.
  - Appena la radio è pronta si apre l'elenco dei suoi brani.
  - Il pulsante **Salva** accanto alla voce salva l'ultima radio creata tra le tue playlist Spotify, come playlist privata. Prima ti chiede il nome, che puoi cambiare. Compare solo se c'è una radio non ancora salvata.
  - **Non serve nessuna chiave.** Chi ha un account **Last.fm Pro** può inserire nelle impostazioni la sua chiave API Last.fm: la radio partirà allora dal singolo brano invece che dall'artista. Dal 1° dicembre 2026 le chiavi Last.fm funzionano solo con Pro. Se Last.fm non risponde, l'app usa comunque Deezer.
- **✦ Discover Weekly** (*Scopri settimanale*): Spotify non la include nell'elenco delle playlist, quindi va collegata una volta con il suo link. Nell'app Spotify apri la playlist, poi *⋯ → Condividi → Copia link*, e incolla il link nell'app karaoke.
  - Spotify non permette di leggerne l'elenco dei brani, quindi l'app lo **ricava dalla coda di riproduzione**.
    - Alla prima riproduzione legge subito il brano in corso e i successivi, circa 20. Poi completa l'elenco a ogni cambio brano.
    - L'elenco resta salvato sul telefono: la volta dopo è già pronto e si possono usare elenco brani e ordine per titolo o cantante.
    - Quando la playlist cambia (Discover Weekly ogni lunedì), l'app se ne accorge alla riproduzione successiva e ricomincia la lettura.
    - **Eliminare un brano:** mentre suona Discover Weekly, dopo il cuore compare un **cestino** 🗑. Il brano viene tolto dall'elenco salvato nell'app, saltato subito e saltato di nuovo se dovesse ripassare. Vale fino al rinnovo settimanale. Su Spotify la playlist resta com'è.
- **＋ Aggiungi playlist da link:** come sopra, per qualsiasi altra playlist che non compare, ad esempio *Release Radar* o i *Daily Mix*. La ✕ la toglie dall'elenco.

<br clear="right">

### Ricerca di un brano

Tocca la lente in alto e scrivi titolo o cantante. I risultati arrivano mentre scrivi, 10 alla volta; *Altri risultati* carica i successivi.

- **Tocco su un risultato:** il brano parte subito, poi la riproduzione continua con il resto del suo album.
- **+ coda:** aggiunge il brano alla coda di Spotify, dopo quello in corso.

Sul PC la ricerca si apre anche con il tasto `/`.

### Elenco brani e ordine

<img src="docs/08-brani-v3.png" width="240" align="right" alt="Elenco dei brani">

**Elenco brani:** l'icona a lista apre i brani della playlist in corso, con ricerca e durata. Accanto alla durata compare una **stella piena** ★ se il brano è in una delle tue playlist, altrimenti un **cuore pieno** ♥ se è tra i brani che ti piacciono. Il brano in riproduzione è in verde. Toccando un brano parte quello, e la playlist continua da lì.

**Ordine:** il pulsante in alto a destra nella schermata dell'elenco brani gira tra tre modalità.

- **Titolo:** brani in ordine alfabetico per titolo.
- **Cantante:** in ordine alfabetico per artista, poi per titolo.
- **Casuale:** ordine casuale di Spotify.

Cambiando ordine, il brano in corso continua dal punto in cui eri. La scelta vale anche per le playlist che avvii dopo.

<br clear="right">

### Impostazioni

<img src="docs/06-impostazioni-v3.png" width="240" align="right" alt="Impostazioni">

- **Riproduci su:** elenco dei dispositivi Spotify disponibili. Toccandone uno la musica passa lì.
  - **Questo dispositivo** (etichetta **TU**) è il telefono su cui stai usando l'app. Viene riconosciuto da solo, oppure lo indichi con *È questo*.
  - Play parte sempre su questo dispositivo, a meno che tu non abbia scelto un altro dispositivo dall'elenco.
  - Se Spotify non è aperto sul telefono, un pulsante **Apri Spotify** lo apre.
- **Grandezza testo:** − / + da 1/10 a **Max**, come il pizzico. Parte da **5/10**.
  - **Da 1 a 9:** tutte le righe del brano hanno la stessa grandezza. Il 5 è la grandezza con cui ci sta il 90% delle righe del brano. Sotto il 5 la grandezza scende in modo graduale fino all'1, che è poco più di un quarto del 5. Sopra il 5 ogni livello aggiunge circa l'11%. Dal 6 in su, le righe che non ci stanno si fermano alla grandezza massima possibile.
  - **Max:** ogni riga riempie tutto lo spazio, quindi le righe corte diventano enormi.
  - **Testo non sincronizzato:** segue la stessa scala.
- **Sincronia:** *Ritarda* / *Anticipa* a passi di 0,25 s, se il testo arriva presto o tardi.
- **Traduzione** e **Mostra riga successiva:** interruttori per attivarle o disattivarle.
- **Lingua della traduzione:** tutte le lingue di Google Traduttore (oltre 130), con i nomi in italiano. L'italiano è la lingua predefinita. Se il brano è già nella lingua scelta, la traduzione non compare.
- **Installa l'app**, **Schermo intero**, **Esci** (disconnette l'account Spotify).
- In fondo: fonte dei testi e della traduzione, e **numero di versione**.

Tutte le scelte restano salvate sul dispositivo.

<br clear="right">

---

## Limiti noti

- **Modalità sviluppatore Spotify:** l'app Spotify creata nella dashboard permette **al massimo 5 utenti autorizzati**, aggiunti a mano in *User Management*. Tutti devono avere Spotify **Premium**. Per aprirla a tutti servirebbe l'accesso esteso di Spotify, che oggi è riservato ad app già affermate e su larga scala.
- **Playlist generate da Spotify** (Discover Weekly, Release Radar, Daily Mix, radio di Spotify): dal 2024 Spotify non le rende disponibili alle app nuove. Non compaiono nell'elenco, non se ne possono leggere i brani e la radio di Spotify non è utilizzabile. Per questo la Radio usa Last.fm e le playlist di Spotify si collegano dal link.
- **Brani delle playlist:** Spotify fornisce l'elenco dei brani **solo per le playlist create da te** e per i *Brani che mi piacciono*. Per le altre l'app ricostruisce l'elenco dalla coda di riproduzione mentre le ascolti, quindi all'inizio può essere parziale. Per le playlist di altri, comprese quelle di Spotify, l'elenco brani e l'ordine per titolo o cantante non sono disponibili. Si possono comunque far partire, anche in ordine casuale.
- **Copertura dei testi:** LRCLIB è un archivio di testi inseriti dagli utenti. I brani molto conosciuti ci sono quasi sempre, quelli meno noti a volte no.
  - L'app cerca prima in modo esatto, poi con il titolo ripulito (senza "Remastered", "feat." ecc.) e infine con una ricerca libera più tollerante.
  - Se LRCLIB non ha il brano, prova con [lyrics.ovh](https://lyrics.ovh), un servizio gratuito che fornisce solo testo semplice, non sincronizzato.
  - Se il testo manca ancora, compaiono i pulsanti **Cerca su LyricFind**, **Cerca su Genius**, **Cerca sul web** e **Incolla testo copiato**.
- **Testi salvati sul telefono:** trovato il testo su un sito, puoi:
  - selezionarlo e scegliere **Condividi → Karaoke** (Android, con l'app installata);
  - oppure **copiarlo** e tornare nell'app, che ti propone **Incolla**.

  L'app lo salva sul telefono abbinato al brano, anche per le altre versioni dello stesso brano, e la volta dopo è già lì. Nelle impostazioni, alla voce **Testo di questo brano**, puoi inserirlo a mano, modificarlo o eliminarlo. Se in futuro LRCLIB avrà il testo sincronizzato, per il karaoke verrà usato quello.
- **Avanzamento parola per parola:** è una stima basata sulla lunghezza della riga. Precisa è la riga, non la singola parola.
- **Traduzione:** usa un servizio Google gratuito e non ufficiale, che potrebbe essere limitato o cambiare. Se non risponde, in fondo alle impostazioni compare "traduzione non disponibile".
- **Niente audio nell'app:** l'app non può suonare la musica da sola né abbassare la voce originale. La musica esce sempre da un dispositivo Spotify.
- **iPhone:** Safari non supporta lo schermo intero vero. L'app installata si apre senza barra degli indirizzi, ma con la barra di stato visibile.

---

## Struttura del progetto

```
index.html              App completa: interfaccia, stili e logica (nessuna dipendenza)
manifest.webmanifest    Manifest PWA: nome, icone, apertura a schermo intero
sw.js                   Service worker: installabilità, avvio offline, aggiornamenti automatici
icon-192.png            Icona app
icon-512.png            Icona app
icon-maskable-512.png   Icona adattiva per Android
apple-touch-icon.png    Icona per iPhone/iPad
docs/                   Screenshot usati in questo README
```

Parti principali di `index.html`:

- **OAuth PKCE:** login, scambio e rinnovo dei token.
- **Lettura stato:** `GET /me/player` ogni 2–3 secondi, con calcolo locale della posizione.
- **Testi e traduzione:** LRCLIB, parsing LRC, traduzione a blocchi con cache per brano.
- **Visualizzazione:** ricerca binaria della dimensione del carattere più grande che entra nel riquadro, ricalcolata a ogni riga e a ogni rotazione.
- **Comandi:** play e pausa, seek, next e previous, shuffle, transfer playback, playlist e libreria.

---

## Pubblicare un aggiornamento

1. Modifica `index.html` e aggiorna la costante `APP_VERSION`.
2. In `sw.js` incrementa il numero in `CACHE` (es. `karaoke-v14` → `karaoke-v15`).
3. Fai commit e push su `main`. GitHub Pages pubblica in 1–2 minuti, e le app installate si aggiornano da sole alla successiva apertura.

---

## Privacy

- Non c'è nessun server dell'app. Tutto avviene nel browser di chi la usa.
- Client ID, token di accesso Spotify e impostazioni sono salvati solo nel `localStorage` del dispositivo. **Esci** cancella il token.
- Le richieste partono dal dispositivo verso Spotify per riproduzione e libreria, verso LRCLIB con titolo, artista, album e durata del brano, e verso Google con il testo da tradurre.

---

## Licenza e note legali

- Codice distribuito con licenza **MIT**: vedi [LICENSE](LICENSE).
- Progetto **non ufficiale**, non affiliato né approvato da Spotify. *Spotify* è un marchio di Spotify AB.
- I testi delle canzoni appartengono ai rispettivi autori. L'app li mostra per uso personale leggendoli da LRCLIB, ma non li conserva né li distribuisce.

---

<sub>Parole chiave: karaoke, Spotify, testi sincronizzati, testo canzoni, lyrics, synced lyrics, LRC, LRCLIB, traduzione testi canzoni, traduzione in italiano, sing along, PWA, progressive web app, Android, iPhone, Spotify Web API, Spotify Connect, Spotify karaoke app, lyrics translation.</sub>
