# VoiceFollowing

**Bring your band into the rehearsal room.** Start with a song, turn down the part you want to play and keep the rest of the arrangement. On stage, follow the lyrics, see what comes next and reach the mixer without leaving the song.

![VoiceFollowing LIVE showing the active lyric, the setlist and a six-channel rehearsal mix](docs/live.png)

*The guide vocal is muted. Drums, bass, guitar, piano and the remaining instruments stay in the mix. The screen uses demo material.*

## Downloads

This repository hosts application downloads, release notes and issue reports. Developers can find the audio library and its [integration guide](https://github.com/tnzxpool/StemBatch/blob/main/docs/API.md) in the separate StemBatch repository.

Choose **one** package for your computer. These are VoiceFollowing **1.1.0 RC3** preview builds. The checksums let you verify each archive before opening it.

| Platform | Package | Archive | Checksum |
| --- | --- | --- |
| Windows x64 | Studio + LIVE | [Download 295.7 MB](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/v1.1.0-rc3-r3/VoiceFollowing-1.1.0-RC3-Windows-x64-r1.zip) | [SHA-256](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/v1.1.0-rc3-r3/VoiceFollowing-1.1.0-RC3-Windows-x64-r1.zip.sha256) |
| Mac Intel | Studio + .vfset | [Download 34.8 MB](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/v1.1.0-rc3-r3/VoiceFollowing-1.1.0-RC3-macOS-Intel-r3.zip) | [SHA-256](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/v1.1.0-rc3-r3/VoiceFollowing-1.1.0-RC3-macOS-Intel-r3.zip.sha256) |
| Mac Apple Silicon | Studio + .vfset | [Download 33.8 MB](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/v1.1.0-rc3-r3/VoiceFollowing-1.1.0-RC3-macOS-Silicon-r3.zip) | [SHA-256](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/v1.1.0-rc3-r3/VoiceFollowing-1.1.0-RC3-macOS-Silicon-r3.zip.sha256) |
| Linux x86_64 | Studio + .vfset | [Download 22.0 MB](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/v1.1.0-rc3-r3/VoiceFollowing-1.1.0-RC3-Linux-x86_64-r3.tar.gz) | [SHA-256](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/v1.1.0-rc3-r3/VoiceFollowing-1.1.0-RC3-Linux-x86_64-r3.tar.gz.sha256) |

[RC3 revision 3 files and release notes](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/tag/v1.1.0-rc3-r3) · [Earlier builds and separate LIVE players](https://github.com/tnzxpool/VoiceFollowing-Releases/releases)

The automatically generated GitHub source archives here contain documentation and pictures. Download the named application package above.

## Your first rehearsal

Open Manuale.html for a quick guide in 30 languages. To try the player before importing your own music, open Quattro-accordi.vfset from Setlists. Windows, macOS and Linux show completed blocks for supported specialist models. After two blocks, the time estimate covers the remaining separation work. Encoding and validation follow.

1. **Bring in a recording.** Choose an MP3 you have permission to use. Start with a short song. Review the model source, size and terms before approving any download.
2. **Listen to a part.** Open Studio, move to the chorus and switch tracks at the same point. Use the eight-second loop to hear the difference. Try extracting backing vocals from the vocal track or strings from Other.
3. **Hear the result.** A new instrument joins the song and LIVE mixer automatically at zero volume. Use the play control on its row to audition it. Raise its level in LIVE and reduce the source if the same part plays twice. Compare existing parts before replacing them. On Mac, mixed results require confirmation.
4. **Build a set.** Add lyrics and chords, arrange the songs and set the backing and click for each one. Open LIVE when preparation is complete.

## What you can do

| Area | Controls and workflow |
| --- | --- |
| Songs | Import local audio, look up a title and performer, select a version, follow progress through separation, MP3 saving, validation and optional alignment. |
| Studio | Audition from the waveform, loop a passage, filter one track or recalculate from the original mix. Compare and save the take you prefer. |
| Instruments | Work with voice, drums, bass, guitar, piano and other sounds. Specialist profiles include backing vocals, strings, woodwinds, brass, percussion and individual drum parts. |
| Lyrics and chords | Edit lines and instrumental breaks, place multiple chords on a word using `[Am][F]Tonight`, review suggested chords and correct timing by ear. Optional speech alignment needs its own model. |
| Setlists | Order songs and choose backing and click settings per song. See the next song from the stage view. |
| LIVE | Highlight the current line, adjust text size, pause, seek and mix channels. Check the automatic click through tempo changes. On supported Windows setups, turn off the backing and follow your singing with the microphone. |
| Tools | Open contextual help with Ctrl+H, review activity, manage model downloads and move songs with audio archives on Windows. |

## Installation and differences

**Windows x64.** Extract the whole ZIP into a new writable folder. Keep `Programma` beside `VoiceFollowing.exe`. WebView2 is required. Start the executable and open `Manuale.html`. The package includes local Italian and English voice recognition. Keep your previous folder and export songs with audio before moving. Support is optional. Reminders after the first seven days do not lock features.

**Mac Intel or Apple Silicon.** Choose your processor and use Archive Utility. We recommend macOS 13.4 or newer for the bundled ONNX Runtime. Read `STUDIO.txt` and open `VoiceFollowing.command`. RC3 revision 3 adds CREMA chord recognition and local transcription in Italian and English. Choose Transcribe vocals in Songs and approve the Whisper Base download (about 60 MB). Save edited lyrics to realign the words. The audio stays on your computer. The Mac binaries are signed locally and have not been notarized by Apple. Keep the page open during extraction. The older engine reports elapsed time without a block count. Components are locally signed and have no Apple notarization. If the system reports a security problem, stop and keep protections enabled. The launcher can offer FFmpeg and ffprobe if missing.

**Linux x86_64.** The RC3 archive targets Ubuntu 24.04. For Ubuntu 22.04 use [RC2](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/tag/v1.1.0-rc2). Install FFmpeg with ffprobe, extract the archive and run `bash VoiceFollowing.command`. Keep the terminal open while using the local interface.

Mac and Linux include local Whisper Base lyrics and CREMA chord recognition. Studio previews support the six-part Demucs workflow and compatible specialists. These previews omit microphone input, native PCM playback and Windows archive import. For a rehearsal, open a compatible .vfset with audio directly from Setlists. The standalone players below remain available. Local Whisper transcription requires Windows. Prepare tracks ahead of time. A specialist can take longer than the recording, and a quiet instrument can remain in another channel.

## Separate LIVE tools

[Windows exporter](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/live-v0.3.0/Esporta-LIVE-0.3.0-Windows-x64.zip) · [Universal Mac player](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/live-v0.3.0/VoiceFollowing-LIVE-0.3.0-macOS-universal.zip) · [Linux web player](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/live-v0.3.0/VoiceFollowing-LIVE-0.3.0-web-Linux.zip) · [iOS simulator for developers](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/live-v0.3.0/VoiceFollowing-LIVE-0.3.0-iOS-Simulator.zip) · [Demo setlist](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/live-v0.3.0/Scaletta03-demo.zip)

## How StemBatch fits in

VoiceFollowing uses [StemBatch](https://github.com/tnzxpool/StemBatch), an open-source Rust library for audio processing. It turns a request such as “find the choir in this vocal track” into a choice of compatible models, checks free memory and installed tools, then invokes a [local separation worker](https://github.com/tnzxpool/rust-stem-separator). The host supplies the player and mixer. Model weights have their own terms and are acquired separately.

## Report a problem

[Open an issue](https://github.com/tnzxpool/VoiceFollowing-Releases/issues/new) with your version, operating system, action and expected result. For timing issues, add the timestamp and audio output. Keep recordings, lyrics, account details and private screenshots off the public issue tracker.
