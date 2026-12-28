# دقيقة دين app

Static site for Mohamed's دقيقة دين app. `index.html` is the whole app (single file, inline CSS/JS, no external libraries). The Quran text lives beside it as data files under `quran/`.

Live: https://daqiqadeen.github.io/

## Daily sync: `daily.json`

The top card of the app ("سؤال من الشورتات") is driven by `daily.json` at the repo root, fetched by the app at load time with `fetch('daily.json', {cache:'no-store'})`.

Shape:

```json
{
  "date": "2026-12-28",
  "id": "<YouTube Short id>",
  "question": "<the Short's title, verbatim>",
  "answer": ["<description line 1, verbatim>", "<line 2>"]
}
```

Rules:

- `date` is the Cairo date (`YYYY-MM-DD`). The app compares it with today's Cairo date.
- `id` is the Short id from its URL: `https://www.youtube.com/shorts/<id>`.
- `question` must be the Short's title exactly, and `answer` the video description's own lines, with hashtags and subscribe/CTA lines trimmed. Never reword, never invent.
- Only when `date` equals today **and** `question` is non-empty does the app use this entry: it shows that question and «شوف الفيديو» opens `https://www.youtube.com/shorts/<id>`.
- Otherwise (no file, another date, or an empty question) the app falls back to a question from the channel's Shorts and the button opens `https://www.youtube.com/@daqiqadeen/shorts`, which can never be a dead link. An id-only entry (`"question": ""`) is deliberately the fallback state, used while a Short is still scheduled.

Update it after each 19:30 Short goes public: replace the four fields and commit `daily.json` on `main`. GitHub Pages redeploys in about 2-3 minutes; verify `https://daqiqadeen.github.io/daily.json` and then the card at phone width.

## Quran data

- `quran/index.json`: 114 entries `{n, name, type, ayas, chunk}`.
- `quran/chunk-01.json` … `chunk-11.json`: arrays of surahs `{n, name, type, basmala, ayat[]}`. The app fetches only the chunk that holds the surah being opened, and caches it in memory.
- Text: Tanzil.net Uthmani (quran-uthmani.txt, text version 1.1, Feb 2021, CC-BY), metadata from Tanzil's quran-data.xml v1.0. 6236 verses, per-surah counts equal the canonical counts. The basmala is stored separately (`basmala`) and stripped from verse 1 of every surah except ١ and ٩.

## Note on editing files here

The web upload widget fails on commit in this setup (HTTP 400), so files are added through the repo's file editor: `.../edit/main/<path>` for an existing file, `.../new/main?filename=<path>` for a new one.
