# FirstPass: what's new

The newest version is first.

## 1.5.0 (2026-12-12)

- **Export to Logic Pro:** a new File menu item. FirstPass writes the stems and a Final Cut Pro XML file that Logic opens as a new project: a folder stack per bus, in console order, with the tracks inside in order, the audio lined up, and muted tracks as muted regions. **Open in Logic Pro** at the end does it in one click. (Logic's import doesn't take levels, pans or colours, so those are in the notes.)
- **Mix notes with every export:** a page you can open in any browser or print, with every track's settings (trim, polarity, alignment, filters, gate, EQ, compressor, level, pan and sends) and the reason FirstPass chose each one, plus the busses, reverbs and master. Settings you changed by hand are marked. Useful for learning, or as a starting point in any DAW.
- **Exports go where you choose:** REAPER, Pro Tools and Logic exports each ask where to save, starting in the song's project folder, and each is one self-contained folder you can zip and send. A REAPER export now has its own copy of the stems (taking no extra space on the same drive).
- **Buttons when an export finishes:** Open in REAPER or Open in Logic Pro, Show in Finder, and Open Mix Notes. REAPER no longer opens by itself.

[Download](https://github.com/musicdemo/StudioTools/releases/download/firstpass-v1.5.0/FirstPass-1.5.0.dmg)

## 1.4.0 (2026-10-28)

- **Choose what to export:** Export to REAPER and Export to Pro Tools now open a window where you pick what's included. Track order, folders and colours always come along. **Sounds like FirstPass** and **Organised stems only** set everything at once, and FirstPass remembers your choices for each.
- **REAPER:** choose whether to include polarity and time alignment, faders and pans, mutes, the FirstPass Channel plugin (with filters, gates, EQ and compression each on or off), bus and master processing, the reverbs, the reference and the tempo. A project can now have no FirstPass plugins at all: each track's input trim is then set on its item, so the faders still give FirstPass's balance.
- **Pro Tools:** clean, aligned stems by default. You can also print filters, gates, EQ or compression into the audio (each only on the tracks where it's on: tick Gates alone to get just the gated tracks gated), and print the reverb returns as tracks.
- **Console:** the bus and reverb faders now sit at the end of the track faders, so many more tracks fit on screen; only the master stays pinned on the right. Bus and reverb faders have blue caps.

[Download](https://github.com/musicdemo/StudioTools/releases/download/firstpass-v1.4.0/FirstPass-1.4.0.dmg)

## 1.3.1 (2026-10-23)

- **Safer input levels:** tom tracks that are only hit in a few fills are now measured by their hits, not by the bleed between them. Before, such toms could be turned up by nearly 20 dB and clip. No track's input trim now takes its peaks above -6 dBFS; where that holds a track back, its fader makes up the difference, so the balance stays the same.
- **Drum panning:** the hi-hat, toms and cymbal mics are panned to where they sit in the overheads, so each hit comes from one place, with the hi-hat and toms a little wider. The toms keep their order from one side to the other.
- **Guitar panning:** two electric or two acoustic guitars are panned hard left and right; with more electric parts, the outer pair goes hard and the rest spread between.
- **Changing a track's role:** playback stops while FirstPass prepares the track again, then a window lists what it did (the bus it moved to, EQ, trim, compression and so on).

[Download](https://github.com/musicdemo/StudioTools/releases/download/firstpass-v1.3.1/FirstPass-1.3.1.dmg)

## 1.3.0 (2026-10-21)

The first public release of FirstPass: a reference mix from a folder of stems, in minutes.

- **Prepare a mix automatically:** FirstPass works out what each track is (kick, snare, bass, lead vocal…) and sets it up the way you'd start it yourself: polarity between related mics, input trim, high-pass, gate, EQ, compression, level and pan, with the reason for every decision shown on its strip.
- **Reverb:** a plate or room reverb return, with pre-delay and decay that follow the song's tempo and built-in ducking under the vocal.
- **Bounce:** trim the start and end, fade the tail or add a long fade-out, and save a 24-bit or 16-bit WAV or a 320 kbps MP3.
- **Export to REAPER:** the whole mix as a REAPER project, with the FirstPass plugins carrying the console's settings.
- **Export to Pro Tools** (2025.10 or later): FirstPass builds the session in Pro Tools, with a folder per bus, tracks in console order and coloured by bus, each track's trim, polarity and time alignment written into its audio, and the FirstPass mix and the reference on muted tracks to compare against.
- **Update alerts:** when a new version of FirstPass is out, an alert appears at the right of the toolbar. Click it to see what's new and download it. **FirstPass › Check for Updates…** checks right away.

[Download](https://github.com/musicdemo/StudioTools/releases/download/firstpass-v1.3.0/FirstPass-1.3.0.dmg)
