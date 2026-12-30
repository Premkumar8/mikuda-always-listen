# Mikuda with Always listen

A modified Windows build of [Mikuda](https://github.com/ferdousmikdad/Mikuda) 0.5.1 by Ferdous Mikdad (MIT License). This is not an official release.

## Install

1. Quit Mikuda (Settings > Quit).
2. Open [Mikuda-AlwaysListen-Setup.exe](Mikuda-AlwaysListen-Setup.exe) and press the download button.
3. Run it. It is unsigned, so Windows may warn: More info > Run anyway.
4. In Mikuda, open Settings > Voice and turn on **Always listen**.

SHA-256: `75dc6f2107be2020c32a44c57add27416595345540495da76c148609efa69c5b`

## What is different

- **Always listen** (off until you turn it on): requests need no "Hey Mikuda". The name is still needed while Mikuda works, after a stop or taking over the mouse, while another app plays sound, and after "bye".
- **Claude Code uses Opus for everything.** To go back to the original models: `mikuda.exe brain claude-model auto`.

Turn Always listen off before calls. Turn on Voice ID so that only your voice counts.

It passed Mikuda's automated tests, but was not tried with a real microphone.

`changes.patch` holds every source change, against tag `v0.5.1`.
