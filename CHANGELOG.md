# Changelog

## 0.1.2 · 27 dicembre 2026 (in preparazione)

- Interfaccia Windows 11 con Mica, colori e accento di sistema, font e icone Fluent.
- Indicatore di attività blu sotto la ricerca, senza la riga orizzontale di sfondo.
- La scelta del formato distingue «solo video» e «video + sottotitoli» nella lingua scelta nelle Impostazioni.
- Ricerca dei video più rapida: il componente JavaScript remoto di yt-dlp viene usato solo se necessario per ottenere i formati.
- I sottotitoli incorporati nei video vengono anche salvati accanto al file; con MP4 in formato SRT. Viene richiesta solo la lingua scelta, compresa la variante automatica. Se YouTube limita i sottotitoli o la lingua non è disponibile, il video resta salvato con un avviso.
- Gli eseguibili scaricati per gli aggiornamenti sono accettati solo quando è disponibile un hash SHA-256 valido e corrispondente.
- Test e compilazione Windows automatici a ogni proposta di modifica.

## 0.1.1 · 24 ottobre 2026

- Segnalazioni: il pulsante INVIA le manda direttamente, senza account, tramite il servizio ytdr-report su Cloudflare, che apre una issue su GitHub. La pagina GitHub precompilata resta come alternativa.
- Finestra Informazioni con la descrizione dell'app e i riconoscimenti.
- Elenco download: "Elaborazione..." durante unione e incorporamento al posto di un 100% fermo; "Download completato" a fine lavoro; pulsanti a destra non più tagliati.

## 0.1.0 · 24 ottobre 2026

Prima versione.

- Interfaccia ricalcata su YoutubeDownloader (Tyrrrz): ricerca per link, ID, canale o testo; finestre per video singolo e per playlist, canali e ricerche; elenco dei download con avanzamento, annullamento e riavvio; impostazioni.
- Motore yt-dlp, con priorità al codec H.264 negli MP4.
- Solo audio in MP3, M4A, OGG, FLAC e WAV; solo sottotitoli in SRT, VTT, TXT e RAW, con sottotitoli automatici e traduzioni.
- Aggiornamenti su tre livelli (yt-dlp, correzione rapida `patch.json`, app) e pulsante per segnalare i problemi.
- Interfaccia in italiano e inglese, tema scuro, chiaro o di sistema.
