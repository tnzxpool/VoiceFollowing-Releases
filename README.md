# VoiceFollowing

**1.1.0 RC4 · 1 January 2027** · [Release notes](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/tag/v1.1.0-rc4)

Choose **one download**. Each package includes Studio and LIVE, ready to use.

- **[Download for Windows x64](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/v1.1.0-rc4/VoiceFollowing-1.1.0-RC4-Windows-x64.zip)** · ZIP · 283 MB
- **[Download for Mac · Apple Silicon (M1, M2, …)](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/v1.1.0-rc4/VoiceFollowing-1.1.0-RC4-macOS-Silicon-test1.zip)** · ZIP · Test 1 · 130 MB
- **[Download for Mac · Intel](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/v1.1.0-rc4/VoiceFollowing-1.1.0-RC4-macOS-Intel-test1.zip)** · ZIP · Test 1 · 131 MB
- **[Download for Ubuntu 24.04 x86_64](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/v1.1.0-rc4/VoiceFollowing-1.1.0-RC4-Linux-amd64.deb)** · DEB · 120 MB

**Windows** · Choose **Extract all** in a new folder you can write to. Double-click **VoiceFollowing.exe** and keep the **Programma** folder next to it. Windows may show a [SmartScreen warning](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation) because the launcher is unsigned.

**Mac** · Requires macOS 13.4 or later. Check **Apple menu → About This Mac** for your chip. Unzip and double-click **VoiceFollowing.app** in Finder. These test builds are signed locally and have not been notarized by Apple. [Gatekeeper](https://support.apple.com/en-us/102445) may block them.

**Ubuntu 24.04** · Double-click the **.deb** file, select **Install** and open **VoiceFollowing** from Applications. If an archive viewer opens, choose **Open with → App Center**.

<details>
<summary>First launch, security warnings and the portable Linux archive</summary>

- Only open a download whose source you trust. Keep system protections enabled. Stop if your computer reports malware or a damaged file.
- **Windows** requires [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). If it is already installed, you are set.
- **Mac** may ask to download the audio tools FFmpeg and ffprobe. The app opens in your browser and runs locally.
- **Ubuntu** also installs FFmpeg if needed. Click the icon again to return to Studio. Choose **File → Exit** to quit. [Launcher guide and source](https://github.com/tnzxpool/VoiceFollowing-Community/tree/f241e8c86846e42439f59a85aa146aa2135b6906/live-port/linux-deb) · [DEB SHA-256](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/v1.1.0-rc4/VoiceFollowing-1.1.0-RC4-Linux-amd64.deb.sha256)
- **Portable alternative** · [Linux x86_64 archive](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/v1.1.0-rc4/VoiceFollowing-1.1.0-RC4-Linux-x86_64.tar.gz). Install FFmpeg and ffprobe, extract the TAR.GZ and run `bash VoiceFollowing.command` in the extracted folder.

</details>

**Bring your band into the rehearsal room.** Start with a song, turn down the part you want to play and keep the rest of the arrangement. On stage, follow the lyrics, see what comes next and reach the mixer without leaving the song.

![VoiceFollowing LIVE showing the active lyric, the setlist and a six-channel rehearsal mix](docs/live.png)

*The guide vocal is muted. Drums, bass, guitar, piano and the remaining instruments stay in the mix. The screen uses demo material.*

**VoiceFollowing by Nizix · HTNZ Lab** is free to use, with no registration or activation. [Application source](https://github.com/tnzxpool/VoiceFollowing-Community) · [GPLv3 and component terms](https://github.com/tnzxpool/VoiceFollowing-Community/blob/main/NOTICE.txt) · [Support the project](https://htnzlab.it/voicefollowing/contributo?lang=en)

## New in RC4

- The language picker opens before Songs. The app remembers your choice. Edit lyrics and chords on the white sheet and check the light-blue preview alongside it.
- Try **accordion, harmonica, organ or synthesizer** individually. The download panel now distinguishes network, file verification and installation errors.
- In **Songs**, select an instrument and compare takes at the same point on the waveform. Listening to what remains in **Other** is a temporary preview.
- In the tempo panel, **A** follows detected beats with a click. **B** prepares the backing track and individual stems at a fixed BPM. Check entrances, lyrics and chords before playing live.
- The compact **LIVE** setlist lets you select a song by title. Lyrics and chords have their own reading area.
- The 35 specialist profiles download on demand. **Complete** analysis requires an optional local classifier. Isolation quality depends on the recording.

**Upgrading** · Export your setlist first. Install the DEB or extract RC4 into a new folder, import the archive and check the mix before retiring your previous copy. Automatic lyrics lookup sends song metadata to LRCLIB. You can turn it off in the lyrics options.

**Testing on a Mac?** [Send a short written report](https://github.com/tnzxpool/VoiceFollowing-Releases/issues/new?template=mac-rc4.md). Give your chip, macOS version, what worked and any error. No screenshot is needed. The [release notes](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/tag/v1.1.0-rc4) include an eight-second demo test.

[Changelog](CHANGELOG.md)

<details>
<summary>For developers · Source code, licenses and SHA-256 checksums</summary>

[Application source](https://github.com/tnzxpool/VoiceFollowing-Community/tree/v1.1.0-rc4) · [Component notices](https://github.com/tnzxpool/VoiceFollowing-Community/blob/v1.1.0-rc4/NOTICE.txt) · [Original archive checksums](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/v1.1.0-rc4/SHA256SUMS.txt)

For the application source, use **VoiceFollowing-Source-1.1.0-RC4.zip**. GitHub’s automatic source archives for the distribution repository contain documentation. The release also includes the corresponding Rubber Band and libsndfile sources.

</details>

[All releases and separate LIVE players](https://github.com/tnzxpool/VoiceFollowing-Releases/releases)

## Your first rehearsal

Open Manuale.html for a quick guide in 30 languages. To try the player before importing your own music, open Quattro-accordi.vfset from Setlists. Windows, macOS and Linux show completed blocks for supported specialist models. After two blocks, the time estimate covers the remaining separation work. Encoding and validation follow.

1. **Bring in a recording.** Choose an MP3 you have permission to use. Start with a short song. Review the model source, size and terms before approving any download.
2. **Listen to a part.** In Songs, open the editor on a track, move to the chorus and compare takes at the same point. Use the eight-second loop to hear the difference. Try extracting backing vocals from the vocal track or strings from Other.
3. **Hear the result.** Audition a take before choosing Add or Replace. Adding an instrument leaves the source track intact. Check both levels in the LIVE mixer so the same part does not play twice. Replacing an existing part asks for confirmation.
4. **Build a set.** Add lyrics and chords, arrange the songs and set the backing and click for each one. Open LIVE when preparation is complete.

## What you can do

| Area | Controls and workflow |
| --- | --- |
| Songs | Import local audio, look up a title and performer, select a version, follow progress through separation, MP3 saving, validation and optional alignment. |
| Studio | Audition from the waveform, loop a passage, filter one track or recalculate from the original mix. Compare and save the take you prefer. |
| Instruments | Work with voice, drums, bass, guitar, piano and other sounds. Specialist profiles include backing vocals, strings, woodwinds, brass, percussion and individual drum parts. |
| Lyrics and chords | Edit lines and instrumental breaks, place multiple chords on a word using `[Am][F]Tonight`, review suggested chords and correct timing by ear. Optional speech alignment needs its own model. |
| Setlists | Order songs and choose backing and click settings per song. See the next song from the stage view. |
| LIVE | Highlight the current line, adjust text size, pause, seek and mix channels. Check the automatic click through tempo changes. Turn off the backing and use the microphone to follow the words in Italian or English. |
| Tools | Open contextual help with Ctrl+H, review activity, manage model downloads and move songs with audio archives on Windows, macOS and Linux. |

## Installation and differences

**Windows x64.** Extract the whole ZIP into a new writable folder. Keep `Programma` beside `VoiceFollowing.exe`. WebView2 is required. Start the executable and open `Manuale.html`. The package includes local Italian and English voice recognition. Keep your previous folder and export songs with audio before moving. Windows binaries are unsigned.

**Mac Intel or Apple Silicon.** Choose your processor and use Archive Utility. We recommend macOS 13.4 or newer for the bundled ONNX Runtime. Open `VoiceFollowing.app` from Finder. RC4 includes CREMA chord recognition and local transcription in Italian and English. Choose Transcribe vocals in Songs and approve the Whisper Base download (about 60 MB). Save edited lyrics to realign the words. The audio stays on your computer. The Mac binaries are signed locally and have not been notarized by Apple. Keep the page open during extraction. If the system reports a security problem, stop and keep protections enabled. The launcher can offer FFmpeg and ffprobe if missing.

**Ubuntu 24.04 x86_64.** Use the DEB above to install the application. For Ubuntu 22.04 see [RC2](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/tag/v1.1.0-rc2).

Mac and Linux include local Whisper Base lyrics and CREMA chord recognition. Studio previews support the six-part Demucs workflow and compatible specialists. Use the library import action to keep songs and setlists on this computer. The remove control lets you delete a track while keeping the original mix. Microphone following uses the local browser permission and bundled Italian and English models. Supported MP3 stems can use native PCM playback. Rehearse with your own microphone before using it on stage. For a rehearsal, open a compatible .vfset with audio directly from Setlists. The standalone players below remain available. Prepare tracks ahead of time. A specialist can take longer than the recording, and a quiet instrument can remain in another channel.

## Separate LIVE tools

[Windows exporter](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/live-v0.3.0/Esporta-LIVE-0.3.0-Windows-x64.zip) · [Universal Mac player](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/live-v0.3.0/VoiceFollowing-LIVE-0.3.0-macOS-universal.zip) · [Linux web player](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/live-v0.3.0/VoiceFollowing-LIVE-0.3.0-web-Linux.zip) · [iOS simulator for developers](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/live-v0.3.0/VoiceFollowing-LIVE-0.3.0-iOS-Simulator.zip) · [Demo setlist](https://github.com/tnzxpool/VoiceFollowing-Releases/releases/download/live-v0.3.0/Scaletta03-demo.zip)

## How StemBatch fits in

VoiceFollowing uses [StemBatch](https://github.com/tnzxpool/StemBatch), an open-source Rust library for audio processing. It turns a request such as “find the choir in this vocal track” into a choice of compatible models, checks free memory and installed tools, then invokes a [local separation worker](https://github.com/tnzxpool/rust-stem-separator). The host supplies the player and mixer. Separation model weights have their own terms and are acquired separately.

## Report a problem

[Open an issue](https://github.com/tnzxpool/VoiceFollowing-Releases/issues/new) with your version, operating system, action and expected result. For timing issues, add the timestamp and audio output. Keep recordings, lyrics, account details and private screenshots off the public issue tracker.
