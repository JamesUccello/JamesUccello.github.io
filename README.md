# JamesUccello.github.io

Support + privacy pages for James Uccello's iPhone apps, and `app-ads.txt` for AdMob.

- `app-ads.txt` must stay at the root. Publisher ID: pub-4908433252205053.
- Each app lives in `apps/<slug>/` with `index.html` (support URL) and `privacy.html` (privacy policy URL).
- `play/<slug>/` holds TV/PC editions (installable, offline). `play/zoo-loose/` is the Zoo Loose TV edition: rebuild it with `npm run build:tv` in apps/zoo-loose and copy `dist-tv/` here.
