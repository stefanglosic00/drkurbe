# Dr. Kurbe Center — Dental & Aesthetic Website

Static website for Dr. Kurbe Center, a dental and aesthetic clinic.

## Development

To preview locally:

```bash
# Using Python
python -m http.server 8000

# Using PHP (if available)
php -S localhost:8000
```

Then open http://localhost:8000 in your browser.

## Deployment to Netlify

### Option 1: Drag & Drop
1. Go to [Netlify Drop](https://app.netlify.com/drop)
2. Drag the project folder onto the page
3. Your site will be deployed instantly

### Option 2: Git Integration
1. Push this repository to GitHub/GitLab/Bitbucket
2. Log in to [Netlify](https://app.netlify.com)
3. Click "Add new site" → "Import an existing project"
4. Select your Git provider and repository
5. Build settings:
   - Build command: (leave empty)
   - Publish directory: `.`
6. Click "Deploy site"

### Option 3: Netlify CLI
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login to Netlify
netlify login

# Deploy
netlify deploy --prod
```

## Project Structure

```
.
├── index.html          # Main website file
├── *.webp              # Team member photos
├── skyro.png           # Sky.ro branding
└── README.md           # This file
```

## Features

- Fully responsive design
- Dark luxury aesthetic
- Team member showcase
- Service departments (Stomatologie, Estetică, Dermatologie)
- Contact form
- WhatsApp integration

## Notes

- All images are local `.webp` files in the root directory
- External dependencies (fonts, icons) loaded from CDNs
- WhatsApp link: +40720088880
