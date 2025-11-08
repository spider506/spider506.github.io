# Shaik Feroz Ali – Portfolio

A single‑file HTML/CSS/JS portfolio with EmailJS integration, dark mode, project filter, and certificate modal.

## Structure
```
portfolio-site/
├─ index.html
└─ assets/
   ├─ burp-suite.pptx
   └─ aircrack-ng.pptx
```

## Local Preview
- Use **VS Code → Live Server** (recommended), or open `index.html` directly in your browser.

## EmailJS Setup
The form uses the EmailJS REST API.
IDs are already inserted in `index.html`:
- `service_id: service_r14k3jh`
- `template_id: template_k5up6rc`
- `public_key: OOJqy5GocCVao20SV`

Make sure your EmailJS **Domains** include your GitHub Pages URL:
`https://<your-username>.github.io`

## Deploy to GitHub Pages
1. Create a new repository named e.g. `portfolio`.
2. Upload the files from `portfolio-site/` (keep the **assets** folder).
3. In GitHub: **Settings → Pages → Build and deployment**  
   - Source: **Deploy from a branch**  
   - Branch: **main** (or `master`) / folder: **/** (root)
4. Wait for Pages to build. Your site will be live at:  
   `https://<your-username>.github.io/portfolio/`

## Notes
- The **Send** button posts to EmailJS; if blocked, add your domain to EmailJS trusted domains.
- Double‑click **Contact** cards to copy info.
- The **Theme** button toggles light/dark and is stored in `localStorage`.
