# PracticeLoop

A practice player for musicians, in a single HTML file. Open a song, slow it down **without changing the pitch**, loop the hard part, and speed it up again as you improve. It runs in the browser with no install, no server and no dependencies.

## Features

- **Opens** MP3, AAC/M4A, OGG, FLAC and WAV (whatever your browser can decode).
- **Speed 25–150 %** with no pitch change, or enter a target **BPM** instead of a percentage.
- **Pitch ±12 semitones**, independent of speed, in 0.1 steps for fine tuning.
- **A/B loop** with a gapless seam. Nothing past B is ever played, even when you set B while the song is playing.
- **Easy loop editing:** set A/B at the playhead, drag the handles, or nudge by 0.1 s, 0.01 s or one grid step (hold to repeat).
- **Loop zoom view** with context before and after the loop. You can drag A and B in it for fine placement.
- **Beat grid:** automatic tempo detection, tap tempo, ½ / ×2 correction, and a "Downbeat = playhead" button. Snap A/B to beats, bars, 2 bars or 4 bars.
- **Speed trainer:** raise the speed by a chosen step every N loops, up to a target.
- **Saved loops.** Loops, grid, speed and pitch are remembered per file on your device.
- **Playhead stays in sync** with the audio at every speed and across loop jumps.

## Usage

1. Open `practice-player.html` in a current version of Chrome, Edge or Firefox (desktop or Android).
2. Tap **Open a music file**, or drag a file onto the page.
3. Press play. Set the loop with **A** and **B** at the playhead, or drag the handles.
4. Adjust speed and pitch. Changes apply instantly.

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| Space | Play / pause |
| A / B | Set loop start / end at the playhead |
| L | Loop on / off |
| Z | Show / hide the loop zoom |
| ← / → | Back / forward 5 s |
| ↑ / ↓ | Speed ±5 % |

## Running it on a phone

- **Local file:** copy the HTML file to the phone and open it in Chrome. Some file managers won't open local HTML files, so you may need to type `file:///sdcard/Download/practice-player.html` into Chrome's address bar.
- **Hosted (recommended):** publish it with GitHub Pages (rename the file to `index.html`), open the page in Chrome and choose **Add to Home screen**. HTTPS gives the most reliable audio engine and saved settings.
- **Native app:** the page can be wrapped as an Android app with [Capacitor](https://capacitorjs.com/) if you want.

## How it works

Everything is in one file, with no external libraries.

- **Time stretching** uses WSOLA (waveform-similarity overlap-add): the song is cut into short overlapping segments that are re-joined at the best-matching positions, which changes the tempo without changing the pitch.
- **Pitch shifting** resamples the stretched audio and adjusts the stretch to compensate, so speed and pitch are independent.
- **Looping** happens in the source audio, before stretching. The loop end blends into the audio just before the loop start over a few milliseconds, so there is no click and no audio past B.
- **Position tracking** is exact by construction. The engine records which source position each output block came from, and the page extrapolates from those reports.
- **Playback** runs in an `AudioWorklet` when the browser allows it, otherwise in a `ScriptProcessorNode`. The badge in the top right shows which is in use.
- **Tempo detection** builds an onset curve from the audio, finds the tempo by autocorrelation, then refines tempo and beat position by comb scoring.

## Known limitations

- Tempo detection can find half or double the real tempo (use ½ / ×2) and assumes a steady tempo. The grid will drift on songs that speed up or slow down.
- Stretching at very low speeds (below about 50 %) sounds more "chopped" than at moderate speeds. That is typical of this method.
- Large files are decoded fully into memory (about 10 MB per minute of stereo audio at 44.1 kHz), which may be tight on older phones.
- In some browsers, local `file://` pages may not keep saved settings between sessions.

## License

MIT. Add a `LICENSE` file if you publish this.
