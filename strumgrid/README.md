# Strum Grid

<img src="../assets/strumgrid-icon.png" width="96" align="right" alt="">

**Rhythm guitar parts, strum by strum.**

Strum Grid is a VST3 instrument for building rhythm guitar parts the way a guitarist thinks of
them: down, up, mute, and the chord you're holding. Lay the strums out on a 16th-note grid, type
the chords above them, and hear the part straight away with the built-in guitar sound. When you
like it, drag it onto a track as MIDI.

![The Strum Grid window: two bars of strums under G and C chords](window.png)

[Download the latest version](https://github.com/musicdemo/StudioTools/releases?q=strumgrid&expanded=true) ·
[What's new](CHANGELOG.md)

**Needs** a Mac with Apple silicon or Intel, macOS 11 or later, and a DAW that loads VST3
instruments. It is made and tested with REAPER.

---

## Contents

- [Installing](#installing)
- [Quick start](#quick-start)
- [Strums, mutes and stops](#strums-mutes-and-stops)
- [Chords](#chords)
- [Feel](#feel)
- [Playing with your DAW](#playing-with-your-daw)
- [Dragging the part onto a track](#dragging-the-part-onto-a-track)
- [Patterns](#patterns)
- [Tips and troubleshooting](#tips-and-troubleshooting)

---

## Installing

1. Download `StrumGrid-<version>.dmg` from the
   [latest release](https://github.com/musicdemo/StudioTools/releases?q=strumgrid&expanded=true),
   and quit your DAW.
2. Open it and double-click the **Plug-Ins** folder inside. If there is no folder named **VST3**
   in there, make one.
3. Drag **Strum Grid.vst3** into the **VST3** folder (choose **Replace** when updating). macOS
   asks for your password.
4. Open your DAW and add **Strum Grid** to a track as an instrument.

## Quick start

1. Press the **play** button to hear the starting pattern.
2. Point at any slot in the grid and choose what happens there.
3. Click above a strum to type a chord.
4. Turn on **Sync** and press play in your DAW to hear the part with the song.
5. Drag the **MIDI** tile onto the track, turn **Sync** off, and play.

## Strums, mutes and stops

Each slot is a 16th note, counted along the bottom: **1 e & a**. Point at one for its menu:

| | |
|---|---|
| **↑** | up strum |
| **↓** | down strum |
| **×** | mute: a percussive strum with the strings damped |
| **■** | stop: silences the strings |
| **□** | empty: whatever is ringing keeps ringing |

**Right-click a strum** to accent it. Keep right-clicking to arpeggiate it, one string per 16th,
then one per 8th, and back to a normal strum.

**Bars** sets one to four bars, and **Time** the time signature: 2/4 to 6/4, 6/8, 9/8 or 12/8.
**⌘Z** undoes changes to the grid.

## Chords

Click above a strum and type a chord name, such as `G`, `Cmaj7`, `F#m7` or `D/F#`. It holds until the
next chord.

Major and minor chords, power chords (`5`), `6`, `m6`, `7`, `m7`, `maj7`, `9`, `m9`, `maj9`, `add9`,
`13`, `sus2`, `sus4`, `7sus4`, `7b9`, `7#9`, `dim`, `dim7`, `m7b5` and `aug` all work, with any bass note
after a slash.

**Neck position** chooses where the chords are played: the lowest position, or with the root on
the low E or the A string.

## Feel

- **Rake:** how long the pick takes to cross the strings, from 4 ms (tight) to 90 ms (loose).
- **Swing:** delays the offbeats, up to a full triplet feel. Choose whether the **8ths** or the
  **16ths** swing. In 6/8, 9/8 and 12/8 it's always the 16ths.
- **Humanize:** small differences in timing, loudness and rake. They change each time round.
- **Upstrokes hit top 4 strings:** up strums catch only the higher strings, as they usually do.

## Playing with your DAW

With **Sync** on, Strum Grid uses your DAW's tempo and starts, stops and moves with it. With
Sync off, the play button plays the pattern at the tempo you type.

## Dragging the part onto a track

Drag the **MIDI** tile onto a track, and put Strum Grid on the same track to hear it. Turn
**Sync** off, or you'll hear the grid and the MIDI together.

- The feel you set is written into the notes. To change it later, adjust the grid and drag again.
- **Mutes are very soft notes**, with a velocity of 24 or less. Strum Grid plays any note that soft
  as a mute, so you can turn notes into mutes in your DAW's MIDI editor.
- Other guitar instruments can play the notes too, but will play the mutes as quiet notes.

## Patterns

The **Patterns** menu has built-in patterns to start from. **Save** keeps your own, for use in any
project; the same window lists them so you can delete ones you don't need. What's in the grid is also saved
with your DAW project.

Saved patterns are files in `~/Library/Application Support/Strum Grid/Patterns`. Copy that folder
to use them on another Mac.

## Tips and troubleshooting

- **Strum Grid isn't listed in REAPER:** choose **Settings › Plug-ins › VST** and re-scan.
- **The part plays twice, or sounds thick:** Sync is on while the dragged MIDI plays. Turn it off.
- **Moving a feel slider does nothing:** the track is playing MIDI you dragged earlier. Drag the
  part again.
- **To remove it,** delete **Strum Grid.vst3** from the VST3 folder.
