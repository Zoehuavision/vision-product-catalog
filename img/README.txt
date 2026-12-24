Product photos go here, one file per item number: img/p001.webp, img/p002.webp, ... img/p848.webp

- 500 x 500 px, white background, WEBP
- The page only requests a photo when the id is listed in data/imgindex.json (all 848 ids are already listed)
- If a file is missing the card falls back to the designed “photo on request” placeholder, so a partial set is fine

GitHub web upload limit is 100 files per drag, so the photo pack is split into 9 zips of about 95 files each.
For every zip: repo -> img -> Add file -> Upload files -> unzip the zip and drag its img folder in. Repeat 9 times.
