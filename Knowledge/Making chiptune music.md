---
aliases:
  - Making chiptune music
  - chiptune music
---
# Notes
Full fledge DAW:
Seems like FL Studio + Magical 8bit free plugin is a great way to start.

Simple piano roll:
[Bosca Ceoil](https://yurisizov.itch.io/boscaceoil-blue) is super simple and free, but not rally true 8-bits chiptune.
[FamiStudio](https://famistudio.org/) is free and simple and available on all platforms including Android and Windows.

Tracker (the real deal for chiptunes):
[0CC-FamiTracker](https://github.com/HertzDevil/0CC-FamiTracker) is what [[The Messenger]] actually used and it's free and open source.

Idea:
Since Bosca Ceoil Blue seems the fastest to build the melodies and bass lines, I can do it there, then export in midi if I want to work in FamiStudio, or in XM if I want to work in FamiTracker.

I may use some of these to make a video game such as [[Flee the horde]].

## The Messenger

Composer Eric W. Brown

[[The Messenger]]'s 8-bits music has been made using [0cc-Famitracker](https://github.com/HertzDevil/0CC-FamiTracker), which is a modified version of the original [Famitracker](http://famitracker.com/downloads.php) program with a few subtle differences. I utilized the VRC6 expansion chip (found in some Japanese games like Akumajou Densetsu, the JP version of Castlevania 3) which gave me three additional channels of polyphony to play around with.

For the 16-bit side, I used a program called Deflemask, a multi-chip tracker with Genesis sound support. Defle also has the NES chip as an option but does not have VRC6 support, hence the need to use two different programs. I should mention these programs are all in active development and free to download and use, with a community of users around the world.

([source](https://www.gonintendo.com/archives/289704-the-messenger-composer-details-the-process-of-making-two-soundtracks-in-one-game))

## Famitracker

Seems like there is many forks and abandons, see [reddit](https://www.reddit.com/r/famitracker/comments/n97ve9/where_do_i_download_famitracker/).
The latest version and current standard is [Dn-Famitracker](https://github.com/Dn-Programming-Core-Management/Dn-FamiTracker).
The community views it as a linear progression: Vanilla FT → 0CC → j0CC → Dn-FamiTracker. It includes almost all features from its predecessors plus new additions.

### What about Furnace

If you are looking for more than just NES sounds, many users have migrated to **Furnace**. It supports the NES chips plus dozens of others (Sega, Commodore, etc.) in a single interface. However, for "NES-only" purists, Dn-FamiTracker remains the specialized favorite.

### Comparison with FamiStudio

| **Feature**           | **Dn-FamiTracker (Latest Fork)**                  | **FamiStudio (Latest Version)**                |
| --------------------- | ------------------------------------------------- | ---------------------------------------------- |
| **Interface**         | **Tracker** (Vertical grid, numbers/hex)          | **DAW** (Horizontal piano roll, visual)        |
| **Philosophy**        | "Code" your music for total control.              | "Draw" your music for ease of use.             |
| **Platform**          | Windows only (needs Wine for Mac/Linux).          | Win, Mac, Linux, Android, iOS.                 |
| **Complexity**        | High (steep learning curve).                      | Low (intuitive for modern producers).          |
| **Hardware Accuracy** | Extremely high (top-tier emulation).              | High (but uses slightly different tuning).     |
| **Special Effects**   | Supports "Overclocking" and complex hex commands. | Some advanced effects are harder to implement. |
### Project files

Files: `.ftm`

Since Dn-FamiTracker is the "successor" to the original FamiTracker, you can use files from almost any era of the software.

- **The FamiTracker Archive (GitHub):** This is currently the most reliable "one-stop shop" because the original official forums are often offline. It contains a massive collection of demo songs from various forks (0CC, j0CC, and Dn).
        
    - [Link to FamiTracker Archive](https://github.com/LTVA1/famitracker-archive)
        
- **Battle of the Bits (BotB):** This is a competitive chiptune site. Look for "NSF" or "FamiTracker" battles. Most entries include the original `.ftm` source file so others can learn from them.
    
    - [Link to Battle of the Bits](https://battleofthebits.com/)
        
- **YouTube Descriptions:** Many chiptune artists (like _Ben Burnes_ or _CousinCatnip_) provide Gumroad or Google Drive links to their project files in the descriptions of their FamiTracker tutorials.

## FamiStudio

### Demo projects

Files: `.fms`

FamiStudio makes it much easier because it comes with high-quality demo songs built-in.

The "Demo Songs" Folder: When you install FamiStudio, check the installation directory. It includes iconic recreations like Journey to Silius, Shatterhand, and Silver Surfer. These are perfect for seeing how to handle expansion chips like the VRC6.

Official Website Documentation: The "Importing Songs" and "Sound Engine" sections of the FamiStudio site often link to demo assets used for testing.

Link to FamiStudio Docs

Discord Community: The FamiStudio Discord is extremely active. There is usually a "showcase" or "resources" channel where users share their .fms files for feedback.

# Where to start ?

Starting your journey into chiptune and tracker music is like learning a new language that is half-music and half-computer science. To get that authentic 8-bit (NES, GameBoy) or 16-bit (Genesis, SNES, Amiga) sound, you’ll need to move away from modern "piano rolls" and into the world of vertical "trackers."
## 1. Choose Your "Engine" (The Trackers)

Trackers are vertical sequencers. Instead of horizontal bars, you enter notes and effects into a scrolling grid.

### For 8-Bit (NES, GameBoy, C64)

- **FamiTracker (Windows):** The gold standard for the NES sound. It perfectly emulates the Ricoh 2A03 chip.
    
- **LSDj (GameBoy):** A ROM that runs on actual GameBoy hardware or emulators. Highly portable and widely used by pro chiptune artists.
    

### For 16-Bit (Genesis, SNES, Amiga)

- **DefleMask (Cross-platform):** An excellent "all-in-one" tracker. It emulates multiple chips, including the Sega Genesis (YM2612) and Commodore 64.
    
- **MilkyTracker:** Great for the "Amiga" sound (MOD/XM files). It uses samples rather than synthesized chips, which gives it that gritty, 90s PC game feel.
    

### The "Modern Powerhouse"

- **Furnace Tracker:** This is currently the most recommended tool for beginners who want everything in one place. It is free, open-source, and emulates almost every 8 and 16-bit chip imaginable (including SNES, which is notoriously difficult to track).
    

## 2. Recommended Books & Guides

Since tracker music is a niche field, many "books" are digital manuals or community-written guides.

- **"Understanding Chiptune" by lillstrumpa:** A great digital primer on the theory and history of the genre.
    
- **The DefleMask Manual & Cheat Sheet:** Essential for understanding the "Effect Commands" (like `03` for Portamento or `00` for Arpeggio).
    
- **"Bits and Pieces" by Kenneth B. McAlpine:** A fantastic deep-dive into the technical history and creative processes of early game music.
    

## 3. Essential Tutorials (Video & Web)

You will learn faster by watching someone else enter the code.

- **Ben Burnes (YouTube):** His "How to Use FamiTracker" series is the industry standard for learning the NES sound.
    
- **Button Masher (YouTube):** Specifically check his "How to make SNES Music" and "Furnace Tracker" tutorials. He explains the complex 16-bit synthesis in a very digestible way.
    
- **Inglebard Gaming:** Excellent for Sega Genesis (FM Synthesis) tracking tutorials using DefleMask.
    
- **FamiTracker.org / Wiki:** The definitive technical resource for NES effects.
    

## 4. Concepts You Must Master

To get the sound right, you need to understand the limitations of the era:

|**Concept**|**Description**|
|---|---|
|**Hexadecimal**|Trackers use base-16 numbers (0–9, A–F). You’ll need to know that `0A` is 10 and `0F` is 15.|
|**Monophony**|Most 8-bit channels can only play **one note at a time**. To play a chord, you must rapidly cycle notes (an Arpeggio).|
|**Duty Cycle**|Changing the "width" of a square wave to make it sound hollow or buzzy.|
|**The Noise Channel**|Used for percussion and sound effects (explosions, hi-hats).|

### Where to start today?

I recommend downloading **Furnace Tracker** first. It’s free and lets you switch between 8-bit and 16-bit "systems" easily so you can find which era's sound you enjoy composing for most.

# Asking AI, to make like The Messenger

## Gemini
To capture the sound of _The Messenger_, you need to master the jump between **8-bit (NES style)** and **16-bit (Sega Genesis style)**. The game’s composer, **Rainbowdragoneyes**, famously used actual hardware-accurate "trackers" rather than standard modern software to get that punchy, authentic grit.

Here are the tools and techniques recommended to achieve that specific sound:

### 1. The "Authentic" Route (Trackers)

If you want to match the game exactly, you should use the same software the composer used. Trackers use a vertical timeline and are designed to work within the strict technical limits of old consoles.

- **FamiTracker (8-bit / NES):** This is the industry standard for NES music. It emulates the Ricoh 2A03 chip. It’s free and creates that sharp, biting lead sound and triangle-wave bass heard in the game’s "Past" segments.
    
- **DefleMask (16-bit / Genesis):** This was used for the "Future" segments. It emulates the **YM2612** (the Sega Genesis FM synth chip). It’s perfect for those metallic, "twangy" FM basses and rich, layered synth pads.
    

### 2. The "Modern" Route (DAW + VSTs)

If you prefer using a standard Digital Audio Workstation (like FL Studio, Ableton, or Reaper), you can use VST plugins that emulate those same chips.

|**Goal**|**Recommended VST**|**Why?**|
|---|---|---|
|**8-bit NES**|**Magical 8bit Plug** (Free)|Simple, clean, and captures the core NES waveforms.|
|**All-in-One Retro**|**Plogue Chipsounds**|The "gold standard." It emulates over 15 vintage chips (NES, Game Boy, etc.) with extreme accuracy.|
|**16-bit Genesis**|**Plogue Chipsynth MD**|A high-end emulation of the Genesis YM2612 chip. Very authentic.|
|**16-bit Genesis**|**VOPM** (Free)|A classic, lightweight FM synth that sounds exactly like 90s arcade/Genesis games.|

### 3. Key Sound Design Tips

To get _The Messenger_ vibe, keep these three elements in mind:

- **Fast Arpeggios:** Since the NES had limited channels, composers "faked" chords by rapidly cycling through notes (arpeggios). Use a fast arpeggiator on your lead sounds to get that "bubbly" retro texture.
    
- **Drums:** * For **8-bit**, use "White Noise" for snares and hi-hats.
    
    - For **16-bit**, use crunchy, low-bitrate samples. The Genesis had a specific "distorted" quality to its drums that adds a lot of character.
        
- **The Transition Trick:** In _The Messenger_, the music transitions by swapping the 8-bit tracks for 16-bit tracks while keeping the tempo and melody identical. If you are making a game, consider writing your songs in both styles simultaneously so you can cross-fade between them.
    
### 4. Recommendation for Beginners

If you are just starting out, I recommend **FL Studio** combined with the **Magical 8bit Plug** and **VOPM**. It is the most user-friendly way to start composing without the steep learning curve of a tracker.

## Copilot
Ooh, aiming for that retro-inspired, chiptune-meets-modern-synth vibe like _The Messenger_? That soundtrack is a real gem—crafted by Rainbowdragoneyes using tracker software and a deep love for classic 8-bit and 16-bit aesthetics. 🍄 Here are some tools that can help you capture that same energy:

### 🎛️ Music Creation Tools for _The Messenger_-Style Sound

**1. [Famitracker](http://famitracker.com/)**

- A free Windows-based tracker for creating authentic NES-style music.
- Perfect if you want that crunchy, 8-bit sound with full control over the sound channels.

**2. [DefleMask](https://www.deflemask.com/)**

- A cross-platform tracker that supports multiple retro sound chips (NES, Genesis, Game Boy, etc.).
- Great for switching between 8-bit and 16-bit styles—just like _The Messenger_ does!

**3. [FL Studio](https://www.image-line.com/) + Chiptune Plugins**

- A more modern DAW with a visual interface.
- Use plugins like _Magical 8bit Plug_, _Plogue Chipsounds_, or _YMCK's Magical 8bit Plug_ to get that retro tone.

**4. [SunVox](https://warmplace.ru/soft/sunvox/)**

- A modular tracker with a unique interface.
- Lightweight and powerful, with a bit of a learning curve, but great for experimental retro sounds.

**5. [Bosca Ceoil](https://boscaceoil.net/)**

- Super beginner-friendly and browser-based.
- Limited in complexity, but great for prototyping catchy loops quickly.

Would you like help picking one based on your experience level or the kind of game you're making? I’d love to hear more about your project! 🌿

## ChatGPT
If you want to create music **in the style of _The Messenger_** (that chiptune/8-bit + modern hybrid soundtrack), you’ll want tools that let you combine **retro sounds, rich synths, and expressive sequencing**. Here’s a breakdown of tools artists often use — from beginner-friendly to industry standard.

---

## 🎵 **Track-Level DAWs (Where You Compose & Arrange)**

### 🎹 Beginner → Intermediate

- **FL Studio** – great patterns & step sequencing (popular with chiptune and electronic producers)
    
- **Ableton Live** – excellent for fast sketching, loop-based ideas, and real-time tweaking
    
- **Reaper** – lightweight, inexpensive, super flexible
    

💡 All of these let you load plugins (VSTs) that produce retro sounds.

---

## 🕹️ **Chiptune / Retro Sound Tools**

These give you _authentic_ 8-bit / 16-bit sounds like you hear in _The Messenger_:

### 🎛️ Dedicated Chiptune or Tracker Tools

- **Famitracker** – classic 80s NES-style sound
    
- **DefleMask** – multi-system tracker (NES, SMS, Genesis, GameBoy)
    
- **MilkyTracker** – Amiga-style tracker
    

These are more technical but _very authentic_ for retro feel.

---

## 🎛️ **Synth Plugins (VSTs) for Modern & Hybrid Retro Sounds**

These work inside FL Studio / Ableton / Reaper:

### 🔊 Pure Retro

- **Plogue Chipsounds** – super authentic Nintendo / arcade chips
    
- **Magical 8bit Plug** – free, simple 8-bit square/saw sounds
    
- **Basic 16bit / pulse / noise synths** found in many DAWs
    

### 🎹 Modern + Retro Fusion

- **Serum / Vital** – wavetable synths you can sculpt into hybrid 8-bit + modern tones
    
- **Tal-U-No-LX** – classic analog polysynth vibe that works great with chip-sounds
    
- **Dexed** – free FM synth (Yamaha DX7 style)
    

---

## 🧱 **Sequencers & Tools for Game-Style Music**

If you want _game audio middleware_ friendliness:

- **FamiStudio** – simple NES sound studio that can export to trackers
    
- **SunVox** – tracker/sequencer hybrid that’s powerful and portable
    
- **OpenMPT** – classic tracker with lots of plugins and samples
    

---

## 📌 **Soundfonts & Samples**

Sometimes you just want ready-made instruments:

- **8-bit / game soundfont packs** (SNES, NES, handheld consoles)
    
- Packs with drum hits, pulses, noise hits
    

Load these in a sampler inside your DAW.

---

## 🧠 **Helpful Workflow Tips**

✅ Study _The Messenger_ OST:  
The project blends **chiptune leads, rich pads, dynamic percussion, and hip-hop/Electronic grooves**.

- Use **square waves & triangle waves** for melodies.
    
- Add **modern drums + synth layers** for energy.
    
- Automate filters, pitch bends, and LFOs to mimic expressive motion.
    

---

## 📚 **Learning Resources**

- YouTube “chiptune production” tutorials
    
- Synth-based composition guides
    
- Tutorials on trackers like Famitracker or SunVox
    

---

## 🧠 Quick Starter Stack (Easy Path)

🧩 **DAW:** FL Studio / Ableton  
🎛️ **Chiptune Plug-in:** Magical 8bit Plug + Plogue Chipsounds  
🎹 **Modern Synth:** Serum or Vital  
🥁 **Drums:** 808/909 style + bit-crushed hits


# Resources

- Furnace [Github](https://github.com/tildearrow/furnace)
- Reddit: [how to get started making chiptune?](https://www.reddit.com/r/chiptunes/comments/166m19v/how_to_get_started_making_chiptune/)
- Bosca Ceoil Blue [itch.io](https://yurisizov.itch.io/boscaceoil-blue)
- Bosca Ceoil (archived)  [itch.io](https://terrycavanagh.itch.io/bosca-ceoil)
- Bosca Ceoil [WEB](https://humnom.net/apps/boscaceoil/)

- Basic chiptune music guide [here](https://www.numberanalytics.com/blog/ultimate-chiptune-music-guide)
-  [JummBox](https://jummb.us): This is an online tool for sketching and sharing chiptune melodies.

# Search for more
- Togoda: https://togoda.com/search?query=Making%20chiptune%20music
- Google: https://www.google.com/search?q=Making+chiptune+music
- Google FR: https://www.google.fr/search?q=Making+chiptune+music
- Yahoo Japan: https://search.yahoo.co.jp/search?p=Making+chiptune+music
- Brave: https://search.brave.com/search?q=Making+chiptune+music
- DuckDuckGo: https://duckduckgo.com/?q=Making+chiptune+music
- Yandex: https://yandex.com/search/?text=Making+chiptune+music
- Bing: https://www.bing.com/search?q=Making+chiptune+music

- Reddit: https://www.reddit.com/search/?q=Making+chiptune+music
- Quora: https://www.quora.com/search?q=Making%20chiptune%20music
- Wikipedia: https://www.wikipedia.org/wiki/Making+chiptune+music
- Internet Archive: https://archive.org/search?query=Making+chiptune+music
- Anna's Archive: https://annas-archive.se/search?q=Making+chiptune+music

[Ask AIs](https://tenbin.ai/workspace)
[Ask Perplexity](https://www.perplexity.ai/)
[Ask ChatGPT Search](https://chatgpt.com/?hints=search)
[Ask French SearXNG](https://searx.ox2.fr/search)  ([other SearXNG instances](https://searx.space/))

***
Nodes: 
***
Tags: 
