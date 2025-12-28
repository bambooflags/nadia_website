# Nadzieja Hajduczenia - Tour Guide Website

Landing page website for Nadzieja (Nadia) Hajduczenia, an award-winning multilingual tour guide based in Toruń, Poland.

## Overview

- **Client:** Nadzieja Hajduczenia (ELPIS)
- **Location:** Toruń, Poland
- **Services:** Guided tours, translation, German language teaching
- **Award:** Guide of the Year 2009 (Towarzystwo Miłośników Torunia)

## Languages

The website is available in 5 languages:
- English (`/en/`)
- German (`/de/`)
- Polish (`/pl/`)
- Russian (`/ru/`)
- Ukrainian (`/uk/`)

The root `index.html` auto-redirects visitors based on their browser language.

## Project Structure

```
nadia_website/
├── index.html          # Language selector (auto-redirects)
├── styles.css          # Global styles
├── script.js           # Global JavaScript
├── en/index.html       # English version
├── de/index.html       # German version
├── pl/index.html       # Polish version
├── ru/index.html       # Russian version
├── uk/index.html       # Ukrainian version
├── images/             # Image assets
├── research.md         # Background research document
└── README.md           # This file
```

## Deployment

This is a static website designed for GitHub Pages or any static hosting.

### GitHub Pages

1. Push the repository to GitHub
2. Go to Settings > Pages
3. Select the branch to deploy (usually `main`)
4. The site will be available at `https://username.github.io/repository-name/`

## Contact Form

The contact form uses [FormSubmit](https://formsubmit.co/) for handling submissions without a backend.

### Configuration

- **Email hash:** `357936fbf91e4bf57db5e0173ca5a9d3`
- **Features enabled:**
  - CAPTCHA protection
  - Honeypot spam filter
  - Table email template
  - Localized subject lines per language

### Changing the Email

If you need to change the destination email:

1. Update the form action with the new email: `action="https://formsubmit.co/newemail@example.com"`
2. Submit a test form to trigger activation
3. Click the confirmation link sent to the new email
4. Get the new hash from FormSubmit
5. Update all 5 language files (`en/`, `de/`, `pl/`, `ru/`, `uk/`) with the new hash

The form action is located around line 334 in each language's `index.html`.

## Development

No build process required. Simply edit the HTML/CSS/JS files directly.

To preview locally:
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve
```

Then open `http://localhost:8000` in your browser.

## Browser Support

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile responsive design
- Progressive enhancement for older browsers
