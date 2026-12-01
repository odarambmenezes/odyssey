# Odyssey Tickets panel — source and rollback

Live artifact: https://claude.ai/artifact/3JAv7SUbpTZDeTTHQeSCQg (private to Odara).

| File | What it is |
|---|---|
| `odyssey-tickets.html` | Current source (published as version 14, 2026-12-01). |
| `backup-1795885005-fb8f.html` | The version live before 2026-12-01, saved exactly as served (platform wrapper included). |
| `media/hk/` | Photos and video covers published next to the page for the Project HK discovery deck. |
| `hk-discovery-deck.json` | Copy of the deck JSON written into the Cap · Travel Discovery ticket in Notion. |

## Discovery cards (opt-in)

A `choice` card renders as a discovery card only when it carries `media` (photos published beside the page, paths like `media/hk/x.jpg`) or `video`. Every other card renders exactly as before; a browser test compared the ordinary yes/no and choice cards against the backup and found the markup identical.

Optional card fields: `lede`, `place`, `when`, `cost`, `verify` (shown as a dashed warning chip), `source` (defaults to the `Fonte:` URL in `body`), `map` (Google Maps search text), `gallery` (external photo gallery link), `video {url,title,channel,length,thumb,who}`, `media [{src,w,h,credit,license,page}]`, and `emoji` per option. The answer contract does not change: the chosen option label is the answer.

The artifact CSP blocks images from other hosts and all iframes, so photos ship as published files and videos open on YouTube.

## Rollback

1. Panel only: republish `backup-1795885005-fb8f.html` after removing its first line (the platform wrapper up to `<body>`) and its last line (`</body></html>`), or restore version 1795885005-fb8f from the artifact's history.
2. Deck only: in the Notion ticket, the original card fields are untouched; the new fields can stay (old renderer ignores them) or be removed.
