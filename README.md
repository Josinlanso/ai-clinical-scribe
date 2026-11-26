# AI Clinical Scribe

A browser-based prototype that turns a doctor–patient conversation into a structured clinical note and suggested coding summary, to reduce time spent on documentation.

**Try the full working version (no API key needed, requires a free Claude account):**
https://claude.ai/artifact/YPvfcdhPmNumzH8mWUH3qy

**Live demo of this repository:** https://YOUR-USERNAME.github.io/ai-clinical-scribe/

## What it does

- Accepts a conversation by typing, pasting or browser dictation
- Generates a SOAP note (Subjective, Objective, Assessment, Plan), editable before use
- Suggests ICD-10-CM and CPT codes, each with a short rationale
- Lists documentation gaps a clinician should verify
- Writes a plain-language patient summary
- Copies or downloads the final note as text

## Demo mode and live mode

- **Demo mode (default):** click **Load sample**, then **Generate note**. A pre-written example appears, so anyone can see how the tool works without an account or key.
- **Live mode:** paste your own Anthropic API key to process any transcript. The key is used only in your browser for that request and is never stored by the page. Do not commit a key to the repository.

## Running locally

Download `index.html` and open it in a browser. Nothing to install.

## Technology

Plain HTML, CSS and JavaScript. Live mode calls the Anthropic Messages API directly from the browser.

## Limitations

- Notes and codes are AI-generated suggestions. A licensed clinician must review them, and a certified coder should confirm billing codes.
- Use made-up conversations only. In live mode, transcripts are sent to the Anthropic API, so real patient data would need a secure backend and compliance review.
- Demo mode supports only the built-in sample conversation.

## Possible future work

- Specialty-specific note templates
- Medication and diagnosis extraction tables
- Highlighting which transcript lines support each note statement
- A secure backend so users do not need their own API key

## Disclaimer

This is an educational prototype and not a certified medical device.
