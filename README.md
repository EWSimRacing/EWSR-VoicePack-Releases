# EWSR Race Cast Voice Packs — Commentary Voices for Sim Racing

Official voice pack downloads for **[EWSR Race Cast](https://ewsimracing.gg/racecast)**, the AI commentary app for sim racing. Voice packs are the local audio that lets the Race Cast broadcast booth call your iRacing, Le Mans Ultimate, Assetto Corsa Competizione, Automobilista 2, Project Motor Racing, RaceRoom, and rFactor 2 races live — offline, with no API keys and no per-word voice bills.

## The booth

| Voice | Role |
|-------|------|
| Marvin Makai | Caller — play-by-play, lead changes, big moments |
| Marley Mae | Analyst — strategy, driver arcs, colour commentary |
| Reese Raines | Pit lane reporter — pit stops, penalties, championship context |

English is the primary commentary language, including live championship commentary in Race Cast Pro. Supported Spanish, Italian, and German commentary is available with Pro.

## How to install a voice pack

1. Download the latest .zip from [Releases](https://github.com/EWSimRacing/EWSR-VoicePack-Releases/releases).
2. In Race Cast, go to **Settings > Voice Pack > Install from ZIP**.
3. Select the downloaded file — the app extracts and configures it automatically.

## Automatic updates

Race Cast checks this repo on startup for new voice pack versions. When an update is available, you'll see a notification in the app. Interrupted voice pack updates can recover affected files (Race Cast 2.0).

## What's inside a voice pack

```
Marvin_Marley_VoicePack_v1/
├── voicepack.json          ← version manifest
├── clips/                  ← pre-generated commentary audio
├── fragments/              ← name/number speech fragments
├── cache/                  ← dynamic runtime cache
└── booth/                  ← booth dialogue clips
```

## FAQ

**Do Race Cast voice packs work offline?**
Yes. The pre-generated voice pack runs entirely offline on your PC.

**Do I need an ElevenLabs or OpenAI account?**
No. Voice packs are local audio; there are no API keys or usage bills.

**Which languages are available?**
English, plus supported Spanish, Italian, and German commentary with Race Cast Pro. Live championship commentary is currently English-only.

## Links

- [EWSR Race Cast](https://ewsimracing.gg/racecast) — AI commentary for sim racing
- [Race Cast app releases](https://github.com/EWSimRacing/EWSR-RaceCast-Releases)
- [Changelog](https://ewsimracing.gg/changelog)

---

© EWSimRacing LLC. Voice packs are licensed content for use with EWSR Race Cast — do not redistribute.
