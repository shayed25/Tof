# Document Reader — OCR + Transliteration

A small open-source browser app for reading Bangla + English text from ID-card / birth-registration photos and producing phonetic Roman-script output for Bangla text. It does **not** translate meaning: e.g. `আমি` -> `Ami`; the English word `I` is not translated to `আমি`.

## Run
Open `index.html` in a modern browser. For best results, serve it over localhost or static HTTPS. Select a clear document image and click OCR.

## API / privacy
- No API key and no translation API.
- OCR uses Tesseract.js in the browser; its JS and language data are fetched from the CDN the first time, so initial internet access is required.
- The image is processed in the browser and is not uploaded by this app.
- The included transliteration rules run locally. They are heuristic, not a complete linguistic transliteration engine.

## Important limitations
Name / parent-name / date / number extraction uses simple label matching and can fail on varied layouts or OCR errors. Roman-to-Bangla conversion is deliberately conservative and approximate. Always check extracted identity data against the original document.

## Dependencies
Tesseract.js v5: https://github.com/naptha/tesseract.js (Apache-2.0)

App code is MIT licensed.
