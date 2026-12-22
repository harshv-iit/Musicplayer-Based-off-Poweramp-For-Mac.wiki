# Welcome to the PowerampMac Wiki

**PowerampMac** is a personal, zero-dependency, Poweramp-inspired audiophile music player for **macOS 15.0+**, built purely in Swift (`SwiftUI`, `AppKit`, `SwiftData`, `AVFoundation`, `CoreAudio`, `AudioToolbox`, `Accelerate`).

> **Disclaimer:** This app was heavily AI-assisted ("vibecoded") for personal use and is shared as-is under the MIT License. Compatibility and ongoing support for hardware setups other than the author's own are not guaranteed.

---

## Quick Start & First Launch (Gatekeeper)

1. Download the latest `.dmg` from [Releases](https://github.com/harshv-iit/Musicplayer-Based-off-Poweramp-For-Mac/releases/latest) and drag **PowerampMac** into **Applications**.
2. Because the app isn't notarized with a paid Apple Developer ID, macOS will block the first launch. Either:
   * Go to **System Settings → Privacy & Security → Open Anyway**, **or**
   * Run in Terminal:
     ```bash
     xattr -cr /Applications/PowerampMac.app
     ```
3. Click **`+`** next to **ROOT FOLDERS** (or press `⌘⇧O`) to select your music folders. Folder access persists securely across launches via security-scoped bookmarks.

---

## Hidden Power-User Controls & Gestures

Many controls borrow Poweramp's tactile shortcuts directly on macOS:

### DSP Console
* **Right-click any knob/fader numeric readout** (Balance, Stereo Expand, Volume, Reverb knobs, PEQ Preamp/Gain/Freq/Q, ISO 226 sliders, ReplayGain preamps, Fade durations) → opens the **exact numeric input dialog** (no macOS context menu).
* **Double-click any knob or fader** → resets it to its default value.
* **Hold `Shift` while dragging or scrolling a knob** → extra-fine precision.
* **Right-click the `Equ` pill button** (bottom-left of the EQ tab) → toggles between **Minimum-Phase RBJ EQ** and **Linear-Phase 2049-tap FIR EQ**.
* **Right-click the `DSP` pill** (Now Playing top bar) → quickly toggles **M/S Stereo Expand bypass**.

### Now Playing & Library
* **Double right-click on the album artwork** → opens the built-in **Metadata Editor** *(FLAC, Ogg Opus/Vorbis, and MP3 are writable; MP4/M4A/ALAC are read-only)*.
* **Swipe left / right on album art** → skip to next / previous track.
* **Swipe up on album art** → open Synced Lyrics (**swipe down** on the lyrics header to return).
* **Two-finger horizontal swipe** in library drill-downs → go back.
* **Trackpad pinch-to-zoom** in the library → smoothly morphs between *Compact List*, *Large List*, *Grid*, and *Large Grid*.
* **Trackpad pinch-to-zoom** in Lyrics view → scales lyrics font size.
* **Click the total duration** on the wave seekbar → toggles remaining / total time.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Space` | Play / Pause *(when search isn't focused)* |
| `⌘P` | Play / Pause |
| `⌘→` / `⌘←` | Next / Previous Track |
| `⌘S` | Toggle Shuffle |
| `⌘R` | Cycle Repeat Mode (`Off` → `All` → `One`) |
| `⌘L` | Toggle Synced Lyrics |
| `⌘⇧O` | Add Music Folder… |
| `⌘⇧R` | Rescan Folders |
| `⌘,` | Settings |
| `Esc` | Close DSP Console / active modal |

---

## DSP Signal Chain

Every buffer runs in-place inside `StereoWidthAudioUnit` (bypassing `AVAudioEngine.mainMixerNode`):

```text
ReplayGain / Preamp (Stage 1)
  → Crossfade Overlap Buffer (when armed)
  → 64-bit EQ (Minimum-Phase RBJ TDF-II or 2049-tap Linear-Phase FIR)
  → ISO 226:2023 Adaptive Loudness (4-band Gauss-Newton fit)
  → M/S Stereo Width → Mono Fold → L/R Balance
  → True-Stereo 64-bit Dattorro Plate Reverb
  → Post-Reverb Fade Envelope
  → Master Volume (headroom preservation)
  → 0 dBFS Channel-Linked Safety Limiter
