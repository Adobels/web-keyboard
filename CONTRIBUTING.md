# Contributing Data

Thanks for helping improve MyAlphabet data.

## What Can Be Changed via PR

- Country list (`data/countries.json`)
- Country alphabet definitions (`data/scripts.json`)
- Diacritics lists (`data/diacritics.json`)

## Data Rules

1. Keep JSON valid and UTF-8 encoded.
2. Keep country `code` values stable and unique (ISO-style lowercase codes used in this project).
3. In `data/scripts.json`:
- `baseAlphabet` is the fallback for countries without overrides.
- Add or edit country-specific alphabets under `overrides.<countryCode>`.
4. In `data/diacritics.json`:
- Keep per-country arrays for `lower` and `upper`.
- Include only diacritic/special characters that should appear in diacritics mode.
5. Preserve dictionary order inside alphabet strings where relevant.

## How To Test Before PR

1. Start a local server:
```bash
python3 -m http.server 8080
```
2. Open `http://localhost:8080`.
3. Verify:
- New/updated country appears in the add-script selector.
- Alphabet mode and diacritics mode both render as expected.
- Copy-to-clipboard works.

## PR Checklist

- [ ] Updated only relevant files in `data/` (or explained code changes).
- [ ] Checked rendering in both `alphabet` and `diacritics` modes.
- [ ] Added a short note in PR description explaining what data was changed and why.
