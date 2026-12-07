# grok-model-risk-snapshot

A small, working web app that uses the Grok API to turn a model description into a structured model-risk snapshot, in the style of the US Federal Reserve's SR 11-7 guidance on model risk management.

## What it does

Paste a model description — its purpose, the data it uses, and the model type — and the app calls the Grok API (`POST https://api.x.ai/v1/chat/completions`, model `grok-4`) and returns:

- An overall risk rating: Low, Medium, High or Critical, with a short rationale
- Key risks, each with a severity and an explanation
- An SR 11-7-style validation checklist covering conceptual soundness, data quality, model development and testing, ongoing monitoring, outcomes analysis, and governance and controls

The app is a single static page (`index.html`) with no build step and no server of its own. It calls the Grok API directly from the browser.

## How to run it

1. Get a Grok (xAI) API key from https://console.x.ai/
2. Open `index.html` in a browser — either double-click the file, or serve the folder, for example:

   ```sh
   python3 -m http.server 8000
   ```

   then visit http://localhost:8000/
3. Paste your Grok API key into the "Grok API key" field.
4. Fill in the model purpose, data and model type (or click "Use sample description" to try it with an example credit model).
5. Click "Generate risk snapshot".

Your API key is entered in your browser and sent only to the Grok API (api.x.ai) for that request. It is not stored by this page and is never committed to this repository.

## How it works

`index.html` sends the model description to Grok with a prompt asking for JSON only, in a fixed shape (risk rating, rating rationale, key risks, validation checklist). It parses that JSON and renders the rating, risks and checklist on the page. If the API returns an error or the response cannot be parsed, the page shows the error instead of a snapshot.

## Notes

- This tool produces a quick, structured first-pass assessment. It is not a substitute for independent model validation or for the judgement of a qualified validator.
- This project uses the Grok API. Grok is a product of xAI; this project is not affiliated with or endorsed by xAI.
