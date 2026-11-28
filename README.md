<p align="center">
  <img src="immagini/icon-192.png" alt="Open Worship" width="96" height="96">
</p>

<h1 align="center">Open Worship</h1>

<p align="center">
  Cantici, Bibbia, avvisi e appunti della tua chiesa, in un'unica app.<br>
  <a href="https://rosariomarra.github.io/OpenWorship/"><strong>Apri l'app »</strong></a>
</p>

---

## Cos'è

**Open Worship** è un'app web installabile (PWA) pensata per la vita della chiesa: raccoglie l'archivio dei cantici, la lettura della Bibbia, gli avvisi della comunità e gli appunti personali. Funziona da computer, tablet e smartphone, e si può aggiungere alla schermata Home come una normale app.

L'accesso avviene con l'account Google; i dati sono salvati su [Supabase](https://supabase.com).

## Funzionalità

### Dashboard
- Versetto del giorno, condivisibile come immagine (quadrato, post, storia)
- Ultimo avviso in evidenza, cantici recenti e preferiti
- Ricerca rapida dei cantici

### Cantici
- Archivio con ricerca per titolo, numero o parole del testo
- Preferiti, cantici recenti, dimensione del testo regolabile
- Metronomo con BPM e tempo del cantico, scorrimento automatico
- Accordi con cambio di tonalità e capotasto *(in arrivo)*

### Proiezione (amministratore)
- Proiezione su questo dispositivo o su un secondo schermo con **regia**: anteprima, diretta, schermo nero
- Sfondi a tinta unita, foto, **sfondi animati** o immagine personale
- Scelta del carattere, grandezza, grassetto, maiuscolo
- Transizioni (dissolvenza, scorrimento, zoom, sfocatura) e comandi da tastiera

### Bibbia
- Nuova Riveduta (2006), Riveduta Luzzi (1927), Diodati (1649)
- Lettura a paragrafo come in una Bibbia stampata, modalità a schermo pieno
- Impostazioni di lettura: carattere, grandezza, interlinea, colore della pagina
- Selezione dei versetti: evidenziazione a colori, copia, condivisione, immagine, appunto

### Avvisi e notifiche
- Avvisi della chiesa pubblicati dall'amministratore
- Notifiche push sul telefono, anche con l'app chiusa

### Appunti
- Appunti personali per prediche, studi biblici e riunioni
- Ricerca, filtri per categoria, editor con formattazione, bozza automatica
- Stampa o salvataggio in PDF

### Generale
- Tema chiaro, scuro o automatico
- Grafica responsive per telefono, tablet e computer
- Funzionamento offline delle parti già caricate

## Struttura del progetto

```
OpenWorship/
├── index.html                  Pagina dell'app
├── privacy.html                Informativa sulla privacy
├── manifest.json               Dati per l'installazione come app
├── sw.js                       Service worker (offline e notifiche push): resta nella cartella principale
├── css/
│   └── style.css               Grafica
├── js/
│   ├── script.js               Logica principale (accesso, cantici, Bibbia, avvisi, appunti, notifiche)
│   ├── dashboard.js            Home e versetto del giorno
│   ├── projection.js           Proiezione, regia e secondo schermo
│   ├── scalette.js             Servizi (scalette dei cantici)
│   ├── membri.js               Membri e accesso su approvazione
│   ├── chords.js               Accordi, metronomo, scorrimento
│   ├── chord-editor.js         Editor degli accordi (amministratori)
│   ├── riferimenti.js          Riferimenti incrociati della Bibbia
│   ├── backup.js               Copia di sicurezza (proprietario)
│   └── indietro.js             Tasto e gesto "indietro" su telefono e tablet
├── immagini/                   Logo e icone
├── dati/
│   └── riferimenti/            Riferimenti incrociati, un file per libro
└── supabase/
    ├── sql/                    Tabelle, regole di sicurezza e funzioni del database
    └── functions/
        ├── notifica-avviso/    Notifica push dei nuovi avvisi (pubblicata come "hyper-responder")
        └── notifica-richiesta/ Notifica agli amministratori per le nuove richieste di accesso
```

## Configurazione di Supabase

1. **Accesso con Google** – in *Authentication → Providers* attivare Google; in *Authentication → URL Configuration* aggiungere l'indirizzo dell'app tra i *Redirect URLs*.
2. **Database** – nel *SQL Editor* eseguire i file di `supabase/sql/` in quest'ordine:
   1. `supabase-sicurezza.sql` – regole di accesso a cantici, avvisi e appunti
   2. `supabase-amministratori.sql` – amministratori e proprietario
   3. `supabase-notifiche-push.sql` – dispositivi per le notifiche
   4. `supabase-scalette.sql` – servizi
   5. `supabase-preferiti.sql` – preferiti salvati online
   6. `supabase-membri.sql` – accesso su approvazione
   7. `supabase-notifiche-richieste.sql` – notifica delle nuove richieste di accesso
   8. `supabase-notifiche-avvisi.sql` – notifiche degli avvisi una sola volta e solo ai membri
3. **Notifiche push**
   - in *Edge Functions → Secrets* inserire `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` e `VAPID_SUBJECT` (la chiave privata non va mai pubblicata);
   - pubblicare le funzioni di `supabase/functions/`;
   - creare un *Database Webhook* sulla tabella `avvisi`, evento *Insert*, che chiama la funzione degli avvisi.

## Pubblicazione

L'app è statica: non richiede compilazione. È pubblicata con **GitHub Pages** dal ramo `main`; ogni modifica inviata su `main` viene messa online in pochi minuti.

## Dati di terzi

- **Riferimenti incrociati della Bibbia** (cartella `dati/riferimenti/`): da [OpenBible.info – Cross References](https://www.openbible.info/labs/cross-references/), licenza [CC BY](https://creativecommons.org/licenses/by/4.0/). Per ogni versetto sono tenuti i 5 riferimenti più votati.
- **Testi biblici**: letti in tempo reale da bolls.life (Nuova Riveduta) e getBible (Riveduta, Diodati).

## Autore

Realizzata da **Rosario Marra** – [www.rosariomarra.it](https://www.rosariomarra.it)
