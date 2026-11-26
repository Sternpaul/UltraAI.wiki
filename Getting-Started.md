# Getting started

The fastest way to a singable song:

1. **Install UltraAI Studio** — download the installer from the
   [latest release](https://github.com/Sternpaul/UltraAI/releases/latest) and run it
   (per-user install, no admin rights; on Windows "unknown publisher" → *More info → Run anyway*).
2. **Pick a folder, that's it** — Settings → choose an empty *song library* folder.
   Processing then runs **on this computer** ("On this computer" mode) — no server, no GPU
   needed, expect ~10 minutes per song on a CPU. If you have a faster machine, you can
   *optionally* point Settings at a Linux box over SSH ("On my server via SSH") to speed it up.
3. **Add a song** — paste a YouTube link or drop an audio file. When it is done, the song
   opens for review: red spots are where the machine is unsure, `Tab` or the ⇥ button jumps
   to each one, fix them by dragging notes, and the file saves automatically.

The library folder is a normal UltraStar Deluxe song folder — point USDX at it and sing.
Every save is kept as a version (restore via *Versions* on the song card).

Next: [Editor tutorial](Editor-Tutorial) — layout, shortcuts, review workflow · [Studio](Studio) for setup in detail · [Configuration](Configuration) for all
settings · [Troubleshooting](Troubleshooting) if YouTube rate-limits you (set a cookies file
in Settings).
