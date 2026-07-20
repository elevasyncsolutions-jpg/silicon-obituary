# Silicon Obituary — Hardware Eulogy Generator for Retired Miners

A web tool that generates poetic/epitaph-style eulogies for retired mining hardware. Built for [RustChain Bounties](https://github.com/Scottcjn/rustchain-bounties) (Issue #2308, 17 RTC).

## Features

- **Form inputs**: Hardware name, CPU/Arch, GPU/Hashrate, years served, total RTC mined, favorite memory, reason for retirement
- **Three eulogy tones**: Honorific, Humorous, Technical
- **Styled eulogy page** with In Memoriam, Specifications, Mining History, Final Words (generated poem), and RIP footer
- **Dark vintage terminal theme** — amber on black with scan lines
- **Shareable URLs** — all data encoded in URL hash, no backend required
- **Copy as text** / **Download as image** (via html2canvas) / **Download as text file**
- **Responsive design** — works on mobile and desktop

## Usage

1. Open `index.html` in any browser (or serve via any static HTTP server)
2. Fill in your retired mining rig's details
3. Click **Generate Eulogy**
4. Share the URL or download the result

Or open directly with pre-filled data via URL hash:

```
index.html#hwName=HashBanger&hwRtc=215.5+RTC&...
```

## License

MIT
