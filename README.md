# Can Franko, project portfolio

A static page (canfranko.duckdns.org). No build step.

- `index.html`: the page and its style.
- `projeler.json`: the projects in the list. To add a panel, add an object with `ad` (name), `aciklama` (description), `adres` (address), `durum` (status), `renk` (colour) and `sifreli` (needs a password).
- `fonts/`: Bricolage Grotesque (SIL Open Font License).

The server pulls this repository when something changes (service `instant-updates`), and every 5 minutes as a safety net. Never put customer data, passwords or keys here.

After a change to `index.html`, also change its `version` line, so browsers that kept an old copy load the new one by themselves.
