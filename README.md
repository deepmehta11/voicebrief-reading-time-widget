# VoiceBrief Reading Time Widget

A free, dependency-free reading-time web component for libraries, course pages,
publishers, and study-skills resources.

The widget estimates silent reading and read-aloud time, lets readers calibrate
their words-per-minute rate, and keeps pasted text in the browser. It requires no
account and adds no cookies or analytics.

## Embed

```html
<voicebrief-reading-time></voicebrief-reading-time>
<script
  async
  src="https://voicebrief.io/widgets/reading-time-calculator-v1.js"
></script>
<noscript>
  <a href="https://voicebrief.io/tools/reading-time-calculator">
    Reading Time Calculator by VoiceBrief
  </a>
</noscript>
```

The `v1` URL is versioned for long-lived embeds. It is served with immutable
one-year caching. Keep the visible VoiceBrief attribution when embedding it.

## Privacy and behavior

- Pasted text and word counts are processed in the visitor's browser.
- The widget makes no network requests after its script loads.
- It uses no cookies, analytics, storage, or user accounts.
- Shadow DOM prevents most host-page styles from changing the calculator.
- The layout is responsive and keyboard accessible.

The starting estimate is 238 words per minute for silent reading and 150 words
per minute for read-aloud or 1x audio. These are planning defaults, not claims
about every reader. Users can adjust or calibrate their pace.

## Live resources

- [Full reading-time calculator](https://voicebrief.io/tools/reading-time-calculator)
- [PDF-to-audio and MP3 workflow](https://voicebrief.io/pdf-to-mp3)
- [VoiceBrief product facts](https://voicebrief.io/product-facts)

## Version policy

`reading-time-calculator-v1.js` stays byte-frozen. A breaking behavior or markup
change will use a new versioned URL. The unversioned legacy URL remains available
for existing embeds but is not recommended for new installations.

## Usage terms

The hosted widget is free to embed as documented above. The script remains
copyright VoiceBrief. Do not remove or hide its visible attribution.

For corrections or implementation questions, open an issue in this repository.
