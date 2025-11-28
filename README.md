# Kokob Psychological Counseling — Static Site

This is a simple static scaffold for the Kokob Psychological Counseling website. It includes pages:

- `index.html` — Home
- `about.html` — About
- `services.html` — Services
- `counselors.html` — Counselors
- `registration.html` — Registration form (static)
- `resources.html` — Resources
- `contact.html` — Contact information

How to view locally:

Open `index.html` in your browser (double-click or use a local server).

Quick local server (PowerShell):

```powershell
# Using Python 3 (if installed)
python -m http.server 8000; Start-Process http://localhost:8000
```

Next steps you might want:

- Hook up the registration form to a backend (Node, Flask, or serverless form service).
- Replace placeholder counselor bios and contact details.
- Add images and branding.
- Deploy to Netlify, Vercel, GitHub Pages, or similar.
