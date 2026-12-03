# ബിരിയാണി ചലഞ്ച് – Order site (SKSSF Hajiroad)

Files: `index.html` (public order form) · `admin.html` (admin) · `style.css` · `config.js` · `Code.gs` (Google backend)

## 1. Google Sheet backend (5 min)
1. Create a new Google Sheet → **Extensions → Apps Script**. Delete the sample code, paste all of `Code.gs`, save.
2. Select function **setup** → Run → allow permissions (creates the `Orders` tab).
3. **Project Settings (gear) → Script properties → Add**: `ADMIN_PASSWORD` = a strong password.
4. **Deploy → New deployment → Web app** → Execute as: **Me**, Who has access: **Anyone** → Deploy. Copy the `/exec` URL.
   (After editing Code.gs later: Deploy → Manage deployments → Edit → New version.)

## 2. Website
1. Open `config.js`, paste the `/exec` URL into `API_URL`.
2. Upload the folder to any static host – Netlify Drop (drag & drop folder at app.netlify.com/drop), Cloudflare Pages, GitHub Pages or Vercel.
3. Share the site link for orders. Admin is at `/admin.html` (not linked publicly).

## Security built in
- Admin password lives only in Script Properties (never in the website code); server returns a 6-hour token; 5 wrong tries lock login for 15 min.
- Every admin action is verified on the server; the public form can only add orders.
- Server-side validation, spreadsheet-formula injection blocking, honeypot + 20 s duplicate guard, write locking.
- Strict Content-Security-Policy, no third-party scripts, noindex on admin.

## Customise
Price / limits: `config.js` **and** the constants at the top of `Code.gs`.
