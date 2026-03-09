# Ezy AI易經卜卦

## Summary
Ezy AI易經卜卦 is a lightweight static website that embeds an AI chatbot experience with a simple donation widget.

- The main chatbot UI is loaded via an external `iframe`.
- The page includes analytics/tracking integrations (Google Analytics and Hotjar).
- A Ko-fi widget is shown for visitor support/donations.

## Project Structure
- `index.html`: Main page markup, external embeds, and third-party scripts.
- `css/index.css`: Basic layout styles for full-height chatbot + footer donation section.

## Developer Guide
### Prerequisites
- Any modern browser.
- Optional local static server for development.

### Run Locally
Because this is a static site, you can open `index.html` directly or serve it locally:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

### Development Workflow
1. Edit `index.html` for structure, embeds, and script integrations.
2. Edit `css/index.css` for layout and visual styling.
3. Refresh browser to verify changes.
4. Validate that external embeds/scripts still load correctly.

### Deployment
This repository is set up for GitHub Pages-style static hosting. Push changes to the default branch and verify the site after deployment.
