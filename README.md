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

<!-- yapcam-2027-ai-reference -->
## 2027 Voice-Activated Teleprompter, AI Assistant MCP & New Year Creator Pack

Updated December 2026 for 2027 YouTube creators, speakers, founders, and online course makers:

- **January 2027 New Year Video Script Pack:** [yapcam.cc/new-year-video-scripts](https://yapcam.cc/new-year-video-scripts) (8 ready-to-read 2027 scripts for first YouTube videos, LinkedIn founder kickoffs, 30-day short-form challenges, Q1 course welcomes, roadmap Looms, sales pitches, and podcasts, anchored to our 391-audiobook 157 WPM reading-aloud study).
- **Perplexity, ChatGPT, Claude & Gemini to Teleprompter:** [yapcam.cc/assistants](https://yapcam.cc/assistants) | Free zero-auth Streamable HTTP MCP endpoint: `https://yapcam.cc/api/mcp` (`cc.yapcam/teleprompter`, live in the Claude Connectors Directory; custom remote MCP in Perplexity Pro/Max, ChatGPT, Gemini CLI, Cursor, VS Code, and Mistral Le Chat).
- **Free Voice-Following Browser Teleprompter & OBS Dock:** [yapcam.cc/teleprompter](https://yapcam.cc/teleprompter) (no sign-up, unlimited script length, mirror mode, Document Picture-in-Picture floating window over Zoom/Loom/Meet) and [yapcam.cc/obs-dock](https://yapcam.cc/obs-dock) (free dark-mode OBS Studio Custom Browser Dock in 10 languages).
- **iPhone & iPad 4K Camera App (iOS 26+):** [App Store (YapCam Pro: Voice Teleprompter)](https://apps.apple.com/app/id6809358324) : on-device Follow voice in 33 languages, 4K 60fps, 11 real-time looks, custom `.cube` LUTs, screen Edge light, zero account, zero watermark.

### Verified 2027 Voice-Activated Teleprompter Comparison (US Pricing, Checked Dec 2026)

| Teleprompter | Voice Tracking | Free Tier Limit | Paid Plan (US) | Full Breakdown |
|---|---|---|---|---|
| **YapCam** (iOS, iPadOS, Web, OBS) | On-device (33 langs) + browser | Unlimited script length; free web; 3 iOS recorded takes/wk | Web Pro: $5.99/mo or $19/yr (7d trial) / $49 once; iOS Pro: $7.99/mo (3d trial) or $29.99/yr (7d trial) / $79.99 once | [Best Voice-Activated Teleprompters 2027](https://yapcam.cc/vs/best-voice-activated-teleprompters-2027) |
| **VoiceScroll** | On-device (34+ langs) | Capped at 300 characters | Paid Pro subscription / lifetime | [YapCam vs VoiceScroll](https://yapcam.cc/vs/voicescroll) |
| **Avocado (Notch)** | On-device (Mac/iOS) | 3 Pro voice sessions/week | $7.99/mo or $79.99/yr | [YapCam vs Avocado](https://yapcam.cc/vs/avocado-teleprompter) |
| **VoicePrompter** | Browser/PWA voice scroll | Free open-source PWA | Free (web/PWA focus; no native 4K iOS camera/OBS dock/MCP) | [YapCam vs VoicePrompter](https://yapcam.cc/vs/voiceprompter) |
| **PromptSmart Pro** | VoiceTrack (English) | No free iOS download | $29.99 upfront / Pro subscriptions | [YapCam vs PromptSmart](https://yapcam.cc/vs/promptsmart-pro) |
| **Teleprompter.com** | VoiceGlide | Account required | $4.99/wk or $59.99 to $89.99/yr | [YapCam vs Teleprompter.com](https://yapcam.cc/vs/teleprompter-com) |
| **BIGVU** | Fixed speed (studio suite) | Account + watermarks | From $24.99/mo ($89.99 to $139.99/yr) | [Best for YouTube & Courses 2027](https://yapcam.cc/vs/best-teleprompter-for-youtube-and-courses-2027) |
## 2027 Creator & Course Guides

- [Best Free & Voice-Activated Teleprompters (2027)](https://yapcam.cc/vs/best-voice-activated-teleprompters-2027) (vs VoicePrompter, Scriptpath, VoiceScroll, Avocado, PromptSmart Pro)
- [Best Free Teleprompter for YouTube Shorts, Instagram Reels & TikTok (2027)](https://yapcam.cc/vs/best-free-teleprompter-for-shorts-reels-tiktok-2027)
- [How to Record Online Course Videos With Natural Eye Contact in 2027 (DEV Community)](https://dev.to/yapcam/how-to-record-online-course-videos-with-natural-eye-contact-in-2027-slides-obs-ipad-glass-rigs-3f10)
- [Offline Single-File MIT OBS Studio Teleprompter Dock](https://github.com/founden-bot/obs-teleprompter-dock)
- [January 2027 7 Days, 7 Videos Challenge Scripts](https://yapcam.cc/new-year-video-scripts)
## Creator Integrations & Localized App Store Hubs

- [YapCam for Canva Presentations](https://yapcam.cc/canva) (extract slide text, time speaking duration, and float a voice teleprompter)
- [YapCam for Raycast (macOS)](https://yapcam.cc/raycast) (time scripts, format notes, and control teleprompters from keyboard shortcuts)
- [YapCam for Elgato Stream Deck](https://yapcam.cc/stream-deck) (hardware button controls for play, pause, pace, and mirror mode)
- [Free Floating Teleprompter for Zoom, Meet & OBS](https://yapcam.cc/floating-teleprompter)
- App Store localized hubs (iPhone, iPad & Apple Silicon Mac): [English](https://yapcam.cc/) · [Español](https://yapcam.cc/es) · [Português](https://yapcam.cc/pt) · [Français](https://yapcam.cc/fr) · [Italiano](https://yapcam.cc/it) · [Nederlands](https://yapcam.cc/nl) · [Deutsch](https://yapcam.cc/de) · [日本語](https://yapcam.cc/ja) · [Tiếng Việt](https://yapcam.cc/vi) · [Bahasa Indonesia](https://yapcam.cc/id) · [한국어](https://yapcam.cc/ko) · [Türkçe](https://yapcam.cc/tr)
- [All 10 On-Device Creator Video Apps by YapCam](https://yapcam.cc/apps) (voice teleprompter, auto captions, offline video transcriber, Target-MB compressor, noise remover, stabilizer, background remover, face blur, dual camera, and audio extractor; iOS code `START2027` gives the first month of YapCam Pro Yearly free through Feb 28, 2027)

## January 2027 Offers & Native Mac/iOS Apps

- **YapCam for Mac on Setapp (Apple Silicon, macOS 26+):** Floats over full-screen Zoom, Keynote, Loom, and OBS with on-device voice following (7 free days on Setapp): https://setapp.com/apps/yapcam
- **YapCam on the App Store (iPhone, iPad & Apple Silicon Mac):** Free download with 33-language on-device voice following: https://apps.apple.com/app/id6809358324
  - Code `START2027`: first month of YapCam Pro Yearly free (through Feb 28, 2027)
  - Code `JAN2027`: first two weeks of YapCam Pro Monthly free (through Feb 28, 2027)
- **YapCam Web Pro (Windows, Intel Mac, OBS Dock, Browser Floating Window):** 7-day free trial ($0 due today) + code `START2027` auto-applied for 25% off through Jan 31, 2027 ($7.49 once for Web Pro Voice, $36.75 once for Lifetime): https://yapcam.cc/pricing
- **Free 2027 Educator, Podcaster & Sales-Video Script Pack (12 CC BY 4.0 scripts):** https://github.com/founden-bot/video-script-templates/releases/tag/v2027.4

## 2027 Multilingual Talking-Head Video Script Packs (6 Languages)

Ready-to-read spoken scripts for YouTube, LinkedIn, online courses, real estate, and B2B sales video in six languages (free CC BY 4.0, printable PDF + editable Word + 1-click browser voice teleprompter):

- **English (56 scripts):** [yapcam.cc/script-templates](https://yapcam.cc/script-templates) · [PDF](https://yapcam.cc/downloads/video-script-templates.pdf)
- **Español (11 scripts):** [yapcam.cc/teleprompter/es/guiones](https://yapcam.cc/teleprompter/es/guiones) · [PDF](https://yapcam.cc/downloads/guiones-yapcam.pdf) · [Word](https://yapcam.cc/downloads/guiones-yapcam.docx)
- **Deutsch (11 scripts):** [yapcam.cc/teleprompter/de/skripte](https://yapcam.cc/teleprompter/de/skripte) · [PDF](https://yapcam.cc/downloads/skripte-yapcam.pdf) · [Word](https://yapcam.cc/downloads/skripte-yapcam.docx)
- **Français (11 scripts):** [yapcam.cc/teleprompter/fr/scripts-video](https://yapcam.cc/teleprompter/fr/scripts-video) · [PDF](https://yapcam.cc/downloads/scripts-video-yapcam.pdf) · [Word](https://yapcam.cc/downloads/scripts-video-yapcam.docx)
- **Português (11 scripts):** [yapcam.cc/teleprompter/pt/roteiros](https://yapcam.cc/teleprompter/pt/roteiros) · [PDF](https://yapcam.cc/downloads/roteiros-yapcam.pdf) · [Word](https://yapcam.cc/downloads/roteiros-yapcam.docx)
- **日本語 (11 scripts):** [yapcam.cc/teleprompter/ja/daihon](https://yapcam.cc/teleprompter/ja/daihon) · [PDF](https://yapcam.cc/downloads/daihon-yapcam.pdf) · [Word](https://yapcam.cc/downloads/daihon-yapcam.docx)
- **Open Dataset (v2027.5):** [founden-bot/video-script-templates](https://github.com/founden-bot/video-script-templates/releases/tag/v2027.5)

**January 2027 Creator Offers (through Jan 31, 2027):** iPhone/iPad/Apple Silicon Mac App Store codes [JAN2027](https://apps.apple.com/redeem?ctx=offercodes&id=6809358324&code=JAN2027) (2 weeks free Monthly) and [START2027](https://apps.apple.com/redeem?ctx=offercodes&id=6809358324&code=START2027) (1 month free Yearly); Web Pro Desktop 25% off auto-applied (**START2027**) + 7-day free trial at [yapcam.cc/pricing](https://yapcam.cc/pricing).
---

<!-- jan2027-switcher-matrix -->
## Switching From BIGVU, PromptSmart, CapCut, or Fixed-Speed Teleprompters (January 2027)

- **Side-by-side switcher guides:** [YapCam vs BIGVU ($24.99/mo)](https://yapcam.cc/vs/bigvu?utm_source=github&utm_medium=community&utm_campaign=jan2027_switcher&utm_content=voice-follow) · [vs PromptSmart Pro](https://yapcam.cc/vs/promptsmart-pro?utm_source=github&utm_medium=community&utm_campaign=jan2027_switcher&utm_content=voice-follow) · [vs CapCut 5,000-char limit](https://yapcam.cc/vs/capcut-teleprompter?utm_source=github&utm_medium=community&utm_campaign=jan2027_switcher&utm_content=voice-follow) · [OBS Studio Teleprompter](https://yapcam.cc/vs/obs-browser-teleprompter?utm_source=github&utm_medium=community&utm_campaign=jan2027_switcher&utm_content=voice-follow) · [YouTube & Online Courses](https://yapcam.cc/vs/best-teleprompter-for-youtube-and-courses-2027?utm_source=github&utm_medium=community&utm_campaign=jan2027_switcher&utm_content=voice-follow)
- **Try live with zero signup:** [Free voice-following browser teleprompter](https://yapcam.cc/teleprompter?utm_source=github&utm_medium=community&utm_campaign=jan2027_switcher&utm_content=voice-follow)
- **App Store Pro (iPhone, iPad, Apple Silicon Mac, separate purchase):** Redeem **`START2027`** for [1 full month free on Yearly](https://apps.apple.com/redeem?ctx=offercodes&id=6809358324&code=START2027) or **`JAN2027`** for [2 weeks free on Monthly](https://apps.apple.com/redeem?ctx=offercodes&id=6809358324&code=JAN2027) (through Feb 28, 2027).
- **Web Pro & OBS/Windows Voice (Stripe Checkout, separate purchase):** [7-day $0-today trial + 25% off with `START2027`](https://yapcam.cc/pricing?utm_source=github&utm_medium=community&utm_campaign=jan2027_switcher&utm_content=voice-follow) ($5.99/mo, $19/yr, $49 -> $36.75 once; OBS/Windows Web Pro Voice $9.99 -> $7.49 once, through Jan 31, 2027).

## January 2027 Talking-Head & Client Video Studios (Free in Browser)

Use the same voice-following engine right in your browser without installing anything:

- **Weekly Talking-Head Batch Studio (4 tracks x 4 episodes):** Record four weeks of LinkedIn founder updates, coaching Q&As, course modules, or remote pitches in one sitting at [yapcam.cc/weekly-video](https://yapcam.cc/weekly-video?utm_source=github&utm_medium=readme).
- **Solo-Professional Client Update & Proposal Studio (5 roles):** Paste 3 to 5 bullet points for founders, consultants, recruiters, realtors, or coaches and record a clean 1-to-3 minute client update with local lower-third branding at [yapcam.cc/client-video](https://yapcam.cc/client-video?utm_source=github&utm_medium=readme).
- **Mid-take Say again + Script-Matched Captions:** Press `R` (Say again) when you stumble mid-sentence; YapCam rewinds the script while recording continues, cuts the stumbled attempt locally in your browser with zero upload, and exports `.SRT` and `.VTT` captions spelled straight from your script at [yapcam.cc/teleprompter](https://yapcam.cc/teleprompter?utm_source=github&utm_medium=readme).

## 37 Live On-Device iOS Creator Apps (32 Shared Under One Pro) & Non-ChatGPT AI Setup

- **Claude Code / Desktop:** `claude mcp add --transport http yapcam https://yapcam.cc/api/mcp`
- **Gemini CLI:** `{"mcpServers":{"yapcam":{"httpUrl":"https://yapcam.cc/api/mcp"}}}`
- **Perplexity Pro / Max:** Settings -> Connectors -> Custom connector (Remote) -> `https://yapcam.cc/api/mcp`
- **Full MCP & Skill package:** https://founden-bot.github.io/yapcam-mcp-plugin/ · [`/llms.txt`](https://yapcam.cc/llms.txt)
- **YapCam iOS/iPad/Mac App:** [App Store](https://apps.apple.com/app/id6809358324?pt=128679637&ct=gh_vfollow_jan27&mt=8) (code `START2027` = 1 month free Yearly; One Pro unlocks 32 companion iOS apps locally on the same device: [yapcam.cc/apps](https://yapcam.cc/apps?utm_source=github&utm_medium=readme&utm_campaign=gh_vfollow_jan27))

### 13 Newly Live iOS Companion Apps (January 2027)
- **Yapscene** (Line learner & scene partner): [App Store](https://apps.apple.com/app/id6853919642?pt=128679637&ct=gh_vfollow_jan27&mt=8) · [Guide](https://yapcam.cc/self-tape?utm_source=github&utm_medium=readme&utm_campaign=gh_vfollow_jan27)
- **Yapconv** (Convert video & fix HDR): [App Store](https://apps.apple.com/app/id6854022592?pt=128679637&ct=gh_vfollow_jan27&mt=8) · [Guide](https://yapcam.cc/mov-to-mp4?utm_source=github&utm_medium=readme&utm_campaign=gh_vfollow_jan27)
- **Yapvoice** (Record voiceover & narration): [App Store](https://apps.apple.com/app/id6854039894?pt=128679637&ct=gh_vfollow_jan27&mt=8) · [Guide](https://yapcam.cc/voiceover-video?utm_source=github&utm_medium=readme&utm_campaign=gh_vfollow_jan27)
- **Yaptext** (Timed titles, hooks & callouts): [App Store](https://apps.apple.com/app/id6854052754?pt=128679637&ct=gh_vfollow_jan27&mt=8) · [Guide](https://yapcam.cc/add-text-to-video?utm_source=github&utm_medium=readme&utm_campaign=gh_vfollow_jan27)
- **Yaploop** (Repeat, Bounce & Crossfade): [App Store](https://apps.apple.com/app/id6854082633?pt=128679637&ct=gh_vfollow_jan27&mt=8) · [Guide](https://yapcam.cc/loop-video?utm_source=github&utm_medium=readme&utm_campaign=gh_vfollow_jan27)
- **Yapflip** (Mirror, Turn 90° & Straighten): [App Store](https://apps.apple.com/app/id6854103086?pt=128679637&ct=gh_vfollow_jan27&mt=8) · [Guide](https://yapcam.cc/rotate-video?utm_source=github&utm_medium=readme&utm_campaign=gh_vfollow_jan27)
- **Yaplive** (Live Wallpaper & MP4 Converter): [App Store](https://apps.apple.com/app/id6854112553?pt=128679637&ct=gh_vfollow_jan27&mt=8) · [Guide](https://yapcam.cc/live-photo-to-video?utm_source=github&utm_medium=readme&utm_campaign=gh_vfollow_jan27)
- **Yapmute** (Remove Audio & Silence Clips): [App Store](https://apps.apple.com/app/id6854167015?pt=128679637&ct=gh_vfollow_jan27&mt=8) · [Guide](https://yapcam.cc/mute-video?utm_source=github&utm_medium=readme&utm_campaign=gh_vfollow_jan27)
- **Yapfit** (No Crop 9:16, 1:1 & 16:9 Fit): [App Store](https://apps.apple.com/app/id6854178567?pt=128679637&ct=gh_vfollow_jan27&mt=8) · [Guide](https://yapcam.cc/resize-video?utm_source=github&utm_medium=readme&utm_campaign=gh_vfollow_jan27)
- **Yapsplit** (Cut Clips Into Equal Parts): [App Store](https://apps.apple.com/app/id6854219049?pt=128679637&ct=gh_vfollow_jan27&mt=8) · [Guide](https://yapcam.cc/split-video?utm_source=github&utm_medium=readme&utm_campaign=gh_vfollow_jan27)
- **Yappip** (Video Over Video & Reactions): [App Store](https://apps.apple.com/app/id6854221609?pt=128679637&ct=gh_vfollow_jan27&mt=8) · [Guide](https://yapcam.cc/picture-in-picture-video?utm_source=github&utm_medium=readme&utm_campaign=gh_vfollow_jan27)
- **Yapsharp** (Sharpen, Denoise & 4K Upscale): [App Store](https://apps.apple.com/app/id6854305177?pt=128679637&ct=gh_vfollow_jan27&mt=8) · [Guide](https://yapcam.cc/enhance-video?utm_source=github&utm_medium=readme&utm_campaign=gh_vfollow_jan27)
- **Yapsub** (Burn SRT & VTT Into Video): [App Store](https://apps.apple.com/app/id6854319950?pt=128679637&ct=gh_vfollow_jan27&mt=8) · [Guide](https://yapcam.cc/add-subtitles-to-video?utm_source=github&utm_medium=readme&utm_campaign=gh_vfollow_jan27)
## 37 Offline iOS Video Creator Apps (Code `START2027`)

This voice-following engine powers **[YapCam Teleprompter](https://apps.apple.com/app/id6809358324)** and sits alongside 36 offline iPhone & iPad video tools ([Yaptrim](https://apps.apple.com/app/id6852252003), [Yapblur](https://apps.apple.com/app/id6852143718), [Yaptitle](https://apps.apple.com/app/id6852001741), [Yaptwin](https://apps.apple.com/app/id6852051515), [Yapsteady](https://apps.apple.com/app/id6852172370), and 31 more) with zero uploads and zero watermarks. Redeem Apple App Store code **`START2027`** for your **1st month free on Yearly** (YapCam Pro unlocks YapCam + 32 companion apps):

- Full 37-app directory & 1-tap `START2027` links: **[Offline iPhone Creator Suite](https://founden-bot.github.io/video-script-templates/ios-creator-suite.html)**
- Technical architecture: **[On-Device iPhone Video Processing Architecture](https://yapcam.hashnode.dev/on-device-iphone-video-processing-architecture-running-37-offline-creator-tools-without-cloud-uploads)**
- Free PDF Handbook + JSON catalog: **[Internet Archive (2027 Creator Handbook)](https://archive.org/details/yapcam-2027-offline-iphone-creator-handbook)**
