# VoiceFollowing | Prove per musicisti

Scegli il pacchetto in base a cosa vuoi provare. Scarica i file indicati nella tabella. Gli archivi automatici *Source code* di GitHub contengono solo i documenti di questa pagina.

| Sistema | Pacchetto | Cosa provare |
| --- | --- | --- |
| Windows x64 | [Studio + LIVE T8.1](https://github.com/tnzxpool/VoiceFollowing-Testers/releases/download/win-v1.0.31-t8.1/VoiceFollowing-1.0.31-T8.1-Win-x64.zip) | Preparazione, separazione, mixer, scaletta, leggio e avvio singolo |
| Mac Intel | [Studio x86_64](https://github.com/tnzxpool/VoiceFollowing-Testers/releases/download/studio-mac-0.1.0/VoiceFollowing-Studio-x86_64.zip) | Anteprima tecnica di StemBatch e Demucs |
| Mac Apple Silicon | [Studio arm64](https://github.com/tnzxpool/VoiceFollowing-Testers/releases/download/studio-mac-0.1.0/VoiceFollowing-Studio-aarch64.zip) | Anteprima tecnica di StemBatch e Demucs |
| Linux x64 | [Studio Ubuntu 24.04](https://github.com/tnzxpool/VoiceFollowing-Testers/releases/download/studio-linux-0.1.0/VoiceFollowing-Studio-Linux-x64.tar.gz) | Importazione e divisione in sei tracce |
| Windows x64 | [Esporta LIVE](https://github.com/tnzxpool/VoiceFollowing-Testers/releases/download/live-v0.3.0/Esporta-LIVE-0.3.0-Windows-x64.zip) | Trasferimento di brani e scalette al leggio |
| macOS 13 o successivo, Intel e Apple Silicon | [LIVE universale](https://github.com/tnzxpool/VoiceFollowing-Testers/releases/download/live-v0.3.0/VoiceFollowing-LIVE-0.3.0-macOS-universal.zip) | Leggio, mixer, click e voce locale quando disponibile |
| Linux con Chromium | [LIVE web](https://github.com/tnzxpool/VoiceFollowing-Testers/releases/download/live-v0.3.0/VoiceFollowing-LIVE-0.3.0-web-Linux.zip) | Riproduzione nel browser da una cartella locale |
| Xcode su Mac Apple Silicon | [Simulatore iOS e iPadOS](https://github.com/tnzxpool/VoiceFollowing-Testers/releases/download/live-v0.3.0/VoiceFollowing-LIVE-0.3.0-iOS-Simulator.zip) | Solo per sviluppatori. Non installabile su iPhone o iPad fisici |
| Mac e web | [Scaletta di esempio](https://github.com/tnzxpool/VoiceFollowing-Testers/releases/download/live-v0.3.0/Scaletta03-demo.zip) | Due brani di prova con suoni sintetici |

## Studio per Mac e Linux

Queste anteprime richiedono FFmpeg e ffprobe installati. Estrai la cartella su disco locale scrivibile. Su Mac apri **VoiceFollowing.command**, su Linux esegui `bash VoiceFollowing.command`. Il programma apre un browser collegato al server locale. Seleziona **Demucs a sei tracce** per un tuo MP3. I modelli non sono inclusi. Leggi le condizioni dei pesi prima di confermare il download. Per chiudere il servizio premi Ctrl+C nel terminale dopo aver terminato le elaborazioni.

Usa Windows per il ricalcolo, gli specialisti integrati e gli archivi Windows. Microfono e percorso PCM nativo non sono ancora integrati in queste anteprime Studio. Per il palco usa il lettore LIVE dedicato.

## Prima prova

Su Windows estrai tutto in una cartella nuova e scrivibile. Lascia intatta la versione che usi per i tuoi brani. Apri **VoiceFollowing.exe** accanto a **Programma**. Serve WebView2 Runtime. I pesi di separazione si scaricano a parte dopo la conferma.

Per LIVE su Mac estrai lo ZIP con Utility Compressione. La firma è locale, senza notarizzazione. Se il sistema blocca l’app, annota l’avviso e lascia attive le protezioni. Sul web apri **linux.html**. Per entrambi estrai la demo, scegli **Apri LIVE** e indica l’intera cartella **Scaletta03**. Parti a volume basso.

## Se incontri un problema

[Apri una segnalazione pubblica](https://github.com/tnzxpool/VoiceFollowing-Testers/issues/new) indicando versione, dispositivo, sistema operativo, azione e risultato. Per problemi di sincronismo indica anche il secondo del brano e l’uscita audio. Ometti registrazioni, testi, indirizzi, dati personali e schermate con informazioni riservate.

[Versioni disponibili e impronte SHA-256](https://github.com/tnzxpool/VoiceFollowing-Testers/releases)
