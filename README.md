# voice-follow

A voice-activated teleprompter engine for the web. Give it your script and what the browser's speech recognition heard, and it tells you which word the reader is on, so the text scrolls as you speak, waits when you pause and catches up when you skip a line.

It is the engine behind the free web teleprompter at [yapcam.cc/teleprompter](https://yapcam.cc/teleprompter), made by the team behind [YapCam](https://yapcam.cc), an iPhone camera whose teleprompter follows your voice.

- No dependencies, no DOM: about 130 lines of TypeScript, built to ES2022 in `dist/`.
- Works with any recognizer that gives you words: the Web Speech API in Chrome, Edge and Safari, or your own.
- Tolerant of what recognizers get wrong: one missed or extra word at each step, plurals and near misses, accents and punctuation.
- Never jumps backwards on a word that merely appears earlier in the script.

## Try it

Open [the live teleprompter](https://yapcam.cc/teleprompter), or clone this repository, serve the folder (for example `npx serve .`) and open `demo.html`: paste a script, press Start listening and read aloud.

## Use it

```js
import { parseScript, spokenWords, followVoice } from "./dist/voice-follow.js";

const { words } = parseScript(scriptText); // paragraphs split on empty lines
let position = 0; // the index of the next word to read

recognition.onresult = (event) => {
  let transcript = "";
  for (let i = event.resultIndex; i < event.results.length; i++) transcript += " " + event.results[i][0].transcript;
  const next = followVoice(spokenWords(transcript), words, position);
  if (next !== null) position = next; // null means: what was heard places the reader nowhere, so wait
};
```

Feed it interim results too: the text then moves while a sentence is still being spoken.

## How it places the reader

The newest heard word must match a script word near the current position, and the words heard before it must match the script words before that one, allowing one missed or extra word at each step. The best-scoring place within a window (a few words back, up to 40 ahead) wins, with a small cost for distance, so a repeated phrase resolves to the nearer copy. A single short word only moves the text when it is the very next word, and a jump back needs a strong match.

Words are compared after lowercasing and removing accents and punctuation. Two words count as the same when they are equal, when one is a long prefix of the other ("catch" and "catches"), or when long words are one letter apart.

## Develop

```sh
npm run build   # src/voice-follow.ts to dist/
npm test        # node --test
```

## Related tools from YapCam

- [Free web teleprompter](https://yapcam.cc/teleprompter): live browser teleprompter powered by this engine
- [Video script timer](https://yapcam.cc/script-timer): words-to-minutes speech length calculator with direct teleprompter hand-off
- [Video script templates](https://yapcam.cc/script-templates): 25 spoken-ready templates for YouTube, TikTok, Reels, courses and speeches
- [YapCam MCP server](https://yapcam.cc/assistants): send scripts directly from Claude or ChatGPT to the teleprompter (`https://yapcam.cc/api/mcp`)
- [YapCam for iPhone](https://apps.apple.com/app/id6809358324): 4K iPhone camera with Follow voice under the front lens

## Free Creator & Developer Tools Powered by `voice-follow`

- **[Free Online Voice-Following Teleprompter](https://yapcam.cc/teleprompter)** (33 languages, mirror mode, zero sign-up)
- **[SRT, VTT & YouTube Transcript to Teleprompter Converter](https://yapcam.cc/srt-teleprompter)** (plus plain script to timed `.srt` / `.vtt` export)
- **[Video Script Timer & Speech Length Calculator](https://yapcam.cc/script-timer)** + **[30-Second Speaking Speed Test (WPM)](https://yapcam.cc/wpm-test)**
- **[56 Editable Video Script Templates (+ Printable PDF)](https://yapcam.cc/script-templates)** & **[36 Video Script Hooks](https://yapcam.cc/video-hooks)**
- **[Teleprompter Distance & Eye-Contact Calculator](https://yapcam.cc/teleprompter-distance)** & **[Printable Speech Cue Card Maker](https://yapcam.cc/cue-cards)**
- **[Reading-Aloud Pace Study (391 Audiobooks, CC BY 4.0 CSV)](https://yapcam.cc/reading-aloud-pace)**
- **[Send Scripts from ChatGPT, Claude & Cursor via MCP](https://yapcam.cc/assistants)** (`https://yapcam.cc/api/mcp`)
- **[YapCam for iPhone & iPad on the App Store](https://apps.apple.com/app/id6809358324)** (4K camera with voice-following teleprompter under the front lens)

## License

MIT

## Related resources from YapCam

- [Free browser teleprompter](https://yapcam.cc/teleprompter): runs `voice-follow` directly in Chrome, Edge, and Safari
- [SRT & transcript to teleprompter converter](https://yapcam.cc/srt-teleprompter): strip timestamps from SRT, VTT, and YouTube transcripts or export timed captions
- [Short-form 60s hook & pacing timer](https://yapcam.cc/short-form-script-timer): test 0 to 3 second hooks and 15s to 90s pacing for Reels, Shorts, and TikTok
- [Camera eye-line & reading-distance calculator](https://yapcam.cc/eye-line-calculator): calculate exact camera distance, focal length sweep, and font size
- [Sponsor ad-read & podcast intro timer](https://yapcam.cc/ad-read-timer): time 15s to 120s host reads with promo-code spelling cushions
- [56 video script templates](https://yapcam.cc/script-templates) (open CC BY 4.0 JSON/CSV dataset: [founden-bot/video-script-templates](https://github.com/founden-bot/video-script-templates))
- [Reading-aloud pace study](https://yapcam.cc/reading-aloud-pace): open CC BY 4.0 dataset measuring 391 audiobooks (157 WPM English median)
- [Public Remote MCP Server](https://yapcam.cc/assistants) (`https://yapcam.cc/api/mcp`): 5 tools for ChatGPT, Claude, and Cursor

## Live Creator Tools & Localized Hubs

- [Interactive Script Timer & Smooth-Scroll Pacing Tool (110 to 180 WPM)](https://yapcam.cc/tools/script-timer)
- [Free Voice-Following Browser Teleprompter](https://yapcam.cc/teleprompter)
- Comparisons: [Elgato Prompter](https://yapcam.cc/compare/elgato) · [Descript Eye Contact](https://yapcam.cc/compare/descript) · [PromptSmart](https://yapcam.cc/compare/promptsmart) · [BIGVU](https://yapcam.cc/compare/bigvu) · [Captions](https://yapcam.cc/compare/captions)
- Localized App Store Hubs: [Español](https://yapcam.cc/es) · [Italiano](https://yapcam.cc/it) · [Nederlands](https://yapcam.cc/nl) · [Português](https://yapcam.cc/pt) · [Français](https://yapcam.cc/fr)

## More Free YapCam Creator Tools & Switcher Guides

- [Zero-Upload Browser Script Timer & Local Cue-Card Previewer (110 to 180 WPM)](https://yapcam.cc/tools/script-timer)
- [10 Teleprompter Switcher Guides (BIGVU, Captions, PromptSmart Pro, CapCut, Descript, Elgato & more)](https://yapcam.cc/vs)
- [15 Creator Script Templates & Camera Setup Hubs](https://yapcam.cc/scripts)
