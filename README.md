# MyAlphabet

Single-page website for exploring Latin-based country alphabets, with copy-to-clipboard character cells and a diacritics-only view.

## Project Structure

- `index.html`: UI and application logic
- `data/countries.json`: list of Latin-script countries (`code`, `flag`, `name`)
- `data/scripts.json`: base alphabet + country-specific script overrides
- `data/diacritics.json`: per-country diacritic characters used by the diacritics mode
- `CONTRIBUTING.md`: how to submit data fixes by PR

## Run Locally

Because the app loads JSON via `fetch`, run it with a local server:

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080).

## Data Contributions

Data is intentionally separated so contributors can submit focused pull requests for country/script/diacritics fixes without editing UI code.
