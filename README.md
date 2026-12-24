# Forest Survival — Updates

Delta update content for the Forest Survival mobile game (Unity, Android).

The in-game launcher fetches `update-manifest.json` from this repository,
compares each file's SHA-256 with the copy already on the phone, and
downloads **only the files that changed** — not the whole game.

- `update-manifest.json` — content version, Arabic release notes, and the
  file list (`path`, `url`, `sha256`, `size`).
- `content/game-config.json` — gameplay tuning the game applies on Play
  (day length, night-creature stats, hunger/thirst rates, welcome message).

Code/engine changes still ship as a new APK; content/config updates are
delivered from here as small delta downloads.
- `content/launcher-music.mp3.b64` — launcher soundtrack (content v3),
  base64-encoded MP3; the game decodes it after download and loops it
  in the main menu. WILDSHROUD v0.2.3+ required for playback.
