# Adithya P — Portfolio

A responsive personal portfolio built with plain HTML, CSS and vanilla JavaScript.

## Project files

All files are kept directly in the project root (no `images/`, `css/`, `js/`, or other asset folders):

- `index.html` — portfolio page
- `style.css` — responsive styling
- `main.js` — mobile navigation and footer year
- `adithya-photo.jpg` — portrait extracted from the supplied resume
- `resume.pdf` — PDF resume

## Run locally

Open `index.html` in a browser, or run a local static server from this directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Resume

Both resume buttons link to `./resume.pdf` and use the browser download attribute.

## Notes

The content is based on the supplied resume. No extra qualifications, dates, projects, or contact details have been added. The supplied resume included a portrait; it has been extracted and saved in the project root. No separate website template file was attached, so the visual design uses a clean engineering-focused layout with a navy/blue palette.
