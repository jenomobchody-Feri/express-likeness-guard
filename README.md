# express-likeness-guard (Express server)

Fake giveaways and scam DMs use creators' faces. Check regularly where yours is used.

| | |
|---|---|
| Kind | Express server |
| Widgets | Face search widget |
| Audience | influencers and their managers |
| Referral code | `YOURCODE` placeholder |
| License | MIT |

## Setup

- `npm install`
- `FACESEEK_REF=YOURCODE npm start` (or copy `.env.example` and export the variables).

```bash
FACESEEK_REF=YOURCODE npm start
```

## Snippet

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## Behaviour

A tiny Express app that renders the page with the widgets, plus `/health`. `widgetHtml()` is exported so you can reuse it in your own templates.

## Limits

- If you add helmet or a CSP, allow https://www.faceseek.online for scripts.
- The referral code is stripped to letters, digits, dash and underscore before it reaches the page.

## Links

- Related: FaceSeek's API resources page, https://www.faceseek.online/resources#api.
- Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).
