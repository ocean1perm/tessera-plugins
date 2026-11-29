# Changelog

## 0.5.0 - 2026-11-29
- Eerste versie van de Spoetnik-vork van de spraakassistent, onder een eigen id `voice_assist_sputnik`: hij staat naast
  de gewone Spraakassistent, met de tegels `plugin:voice_assist_sputnik.assist` en
  `plugin:voice_assist_sputnik.sputnik`.
- Wekzin **Спутник**, de standaard: een eigen microWakeWord-model (`sputnik.tflite`), naast Okay Nabu, Hey Jarvis en
  Hey Mycroft. ESPHome haalt het model bij de build uit deze repository; het scherm haalt zelf niets op.
- De nieuwe tegel **Spoetnik** van 2 × 4, zijn enige maat: terwijl de assistent wacht toont hij `client_connected.jpg`
  met de wekzin boven aan de tegel; terwijl hij luistert, nadenkt of antwoordt toont hij wat de tegel Assistent toont.
- De afbeelding wordt door de Tessera-app uit deze repository gehaald, daarom is de plugin **cloud** en noemt hij de
  host `raw.githubusercontent.com`. Een scherm dat hem niet bereikt houdt de woorden en de gewone indeling van de
  assistent.
- Vraagt Tessera met plugin-API 0.19 (dev).
