# Sputnik voice assistant

Talk to Home Assistant's Assist from the screen. The screen listens for the Russian wake word **«Спутник»** on its
own, and only then sends what you say to Home Assistant; the answer comes from the screen's speaker.

Speech to text, the conversation and text to speech are whatever your Home Assistant uses for Assist: its own
conversation agent with Whisper and Piper, Home Assistant Cloud, or an AI such as OpenAI or Claude. The screen is a
voice satellite in Home Assistant, in the area you give it.

This is the voice assistant with its own wake word and its own 2 × 4 tile: it installs beside the stock Voice assistant
as `voice_assist_sputnik`, with the tiles `plugin:voice_assist_sputnik.assist` and `plugin:voice_assist_sputnik.sputnik`.

## What you need

- A screen with a microphone and a speaker: a board that brings them (the reTerminal D1001, the Guition P4 screens) or a
  plugin that does.
- An Assist pipeline in Home Assistant (Settings, Voice assistants) with speech to text and text to speech.

## Set up

1. In Tessera, open **Plugins**, choose **Sputnik** and tick your screens. Each screen builds once with it. The build
   downloads the wake word model (`sputnik.tflite`) from this plugin's repository, so ESPHome needs the internet then;
   the screen itself downloads nothing.
2. In Home Assistant, open the screen's device (Settings, Devices) and choose its Assist pipeline under
   **Assist pipeline**, if it is not the preferred one.
3. Put a tile on a page:
   - **Assistant** at any size from 1 × 1 to 2 × 4: it says what the assistant does, and a tap asks a question without
     the wake word, or stops one.
   - **Sputnik** at 2 × 4, its only size: while the assistant waits it shows the picture `client_connected.jpg` with the
     words **«Скажите «Спутник»»** at the top of the tile; while it listens, thinks or answers it shows what the
     Assistant tile shows. A tap asks, or stops.
4. Optional: add **Assistant** to a page's top bar (Top bar, Add, From plugins). It shows while the assistant listens,
   thinks or answers.

## On the screen

Hold the top bar, then **Settings**, **Plugins**, **Sputnik**:

- **Wake word**: whether the screen listens for its wake phrase. Off, a tap on a tile still asks.
- **Wake phrase**: **Спутник** (the default), Okay Nabu, Hey Jarvis or Hey Mycroft. The screen recognises the phrase
  itself, with a microWakeWord model in `components/voice_assist_sputnik/microwakeword/`: `sputnik.json` and
  `sputnik.tflite`. Its words, its sounds and its picture are in that folder; a fork of your own can swap them.
- **Wake sound**: a short sound when the screen starts to listen, after the wake phrase or a tap.
- **Thinking sound**: a soft sound, again and again, while Home Assistant works out the answer.
- **Show popup**: a popup over the screen while it listens, thinks and answers (on unless you turn it off). See below.
- **Ask now**: asks a question at once.

The settings are entities of the screen in Home Assistant too ("Wake word", "Wake phrase", "Wake sound", "Thinking
sound", "Show popup"), and the editor shows them in the plugin's details on the screen's Plugins tab. The screen's own
**Microphone** switch, on a board that has one, silences it for the assistant as well.

## The popup

As soon as the screen hears its wake phrase, or you tap a tile, a popup comes over the screen, also when the screen was
dark or asleep. Rings ripple out of the microphone while it listens, an arc turns while Home Assistant thinks, and
under them comes what it heard and then the answer, word by word as the speaker says it; a long answer shows its last
lines. The popup stays 30 seconds after the answer so you can read it again. Its close key, a tap on it or a tap beside
it closes it sooner; while a question goes on, a tap on the popup stops it. It needs Tessera with plugin API 0.18.

The words of the answer come all at once from Home Assistant, at the end of its answer: Home Assistant does not send an
answer in pieces to an ESPHome screen while it is being written. The popup shows them at the pace of speech, in step
with the speaker.

## The 2 × 4 tile

The **Sputnik** tile is 2 × 4 cells and has no other size. It fills its card with `client_connected.jpg` while the
assistant waits, and writes the wake phrase at the top of the card ("Скажите «Спутник»", or what the Wake phrase setting
says, "Tap to ask" when the wake word is off, "Home Assistant is away" when the screen is not connected). The picture
fills the card under those words and is cut to it, the way a photo fills a frame.

A board without pictures (the CYD, the Waveshare 3.5-inch, the Hosyond 4-inch) shows the same words over the assistant's
own layout instead. The tile needs a grid of four rows (the Guition P4 screens); on a smaller grid the editor has no
room for it.

## The picture, and privacy

The wake phrase is recognised on the screen itself; nothing leaves the screen until it is heard or you tap a tile.
After that the question goes to your Home Assistant and on to whatever speech and conversation services its pipeline
uses.

The picture of the 2 × 4 tile is fetched by the Tessera app, not by the screen: from this plugin's own repository
(`raw.githubusercontent.com`), at most once per screen's picture store. That is why the plugin is marked **cloud** and
asks for the host `raw.githubusercontent.com`; it is a static picture of this plugin, and nothing about you is sent with
it. A screen that cannot reach the address keeps the words at the top of the tile and the assistant's own layout under
them.
