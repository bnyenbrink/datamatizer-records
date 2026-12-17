# Datamatizer Records: public pages

The three public pages Epic needs for the Datamatizer Records patient app (fhir.epic.com):

- `index.html`: what the app is
- `terms.html`: terms and privacy (Epic's "Terms and Conditions Secure URL")
- `callback/`: the https sign-in return address (Epic's "Endpoint URI"). It hands MyChart's one-time code to
  Datamatizer listening on the same computer at http://127.0.0.1:8765/callback. PKCE keeps the code useless to
  anyone else; nothing is stored. The code that uses it: Datamatizer, `datamatizer/flavors/medical/mychart.py`.

Served by GitHub Pages at https://bnyenbrink.github.io/datamatizer-records/ (free; moves to a Skye domain later).
