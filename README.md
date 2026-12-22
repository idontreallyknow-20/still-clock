# Still

An ambient clock for your browser. It shows the time in front of a living night sky, and it is made to be left open full screen on a desk, a second monitor or a TV.

**Live:** https://idontreallyknow-20.github.io/still-clock/

![The Still clock reading 10:08 in glowing particles over a moonlit lake](og-image.jpg)

## What it does

- **Five faces:** Glass, Swarm, Flip, Orbit and Nova.
- **Nine palettes.** The Sky palette follows the sun and the weather through the day.
- **Night sky:** stars, constellations, planets and the moon at its real phase, worked out in `js/astro.js`. A timelapse mode runs through the day quickly.
- **Weather:** live from Open-Meteo, or pick clear, rain, storm, snow, blizzard or fog.
- **Alarm** with a nine minute snooze. It rings only while the page is open.
- **Sound:** chimes from every minute to hourly, and an ambient drone. Both can be turned off.
- **Spotify:** sign in to see the current song under the clock, control it, and tint the sky from the album art.
- **Dance to music:** optional, uses the microphone. Audio is analysed in the page and is not recorded or sent anywhere.
- **Display:** brightness, glow, size, dim at night, 12 or 24 hour time, full screen, and a Lite mode for slower computers.
- **Installable** as an app, with a cached copy so it opens offline.

The sky and the live weather are set to one spot in Ontario, Canada. To use your own, change `LOC` in `js/astro.js`.

## Keys

| Key | Action |
| --- | --- |
| `S` | Settings |
| `F` or double click | Full screen |
| `1` to `5` | Pick a face |
| `P` | Next palette |
| `W` | Next weather |
| `T` | Timelapse |
| `M` | Mute |
| `Up` / `Down` | Brightness |
| `Space` | Aurora surge, or snooze when the alarm rings |
| `J` `K` `L` | Previous, play or pause, next (Spotify) |

## Run it

There is no build step. With Node installed:

```
node serve.js
```

Then open http://127.0.0.1:8787/. On Windows you can double-click `start.cmd`.

`desktop/` holds a small Electron version that stays on top of other windows. Run `npm install` and then `npm start` in that folder, or use `start-desktop.cmd`.

## Tests

`node tests/beat.test.js` checks the beat detector. The Python files in `tests/` drive the page with Playwright and need `node serve.js` running.

## Built with

Plain JavaScript, canvas and [three.js](https://threejs.org/), with weather from [Open-Meteo](https://open-meteo.com/).

Made by [Joseph Leung](https://idontreallyknow-20.github.io).
