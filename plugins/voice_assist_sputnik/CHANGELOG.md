# Changelog

## 0.5.0 - 2026-11-29
- First version of the Sputnik fork of the voice assistant, under its own id `voice_assist_sputnik`: it installs
  beside the stock Voice assistant, with the tiles `plugin:voice_assist_sputnik.assist` and
  `plugin:voice_assist_sputnik.sputnik`.
- Wake phrase **Спутник**, the default: a microWakeWord model of its own (`sputnik.tflite`), beside Okay Nabu, Hey
  Jarvis and Hey Mycroft. ESPHome downloads the model from this repository at build time; the screen fetches nothing.
- The new 2 × 4 tile **Sputnik**, its only size: while the assistant waits it shows `client_connected.jpg` with the
  wake phrase at the top of the tile; while it listens, thinks or answers it shows what the Assistant tile shows.
- The picture is fetched by the Tessera app from this plugin's repository, so the plugin is marked **cloud** and names
  the host `raw.githubusercontent.com`. A screen that cannot reach it keeps the words and the assistant's own layout.
- Needs Tessera with plugin API 0.19 (dev).
