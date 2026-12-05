# Flavors of Brazil - Visual Cookbook Landing Page

Corrected static package for GitHub and Vercel. All site files are located at the repository root so Vercel can publish them without a build step or a custom root-directory setting.

## Included files

- `index.html` - sales page
- `styles.css` - responsive design
- `script.js` - interactions and checkout tracking
- `assets/` - all WebP images used by the page
- `vercel.json` - cache headers for static assets

## Publish with GitHub and Vercel

1. Extract the ZIP before uploading.
2. Upload every extracted file and the complete `assets` folder to the root of the GitHub repository.
3. In Vercel, import that repository and select **Other** as the framework preset.
4. Leave **Root Directory** as the repository root.
5. Leave **Build Command** and **Output Directory** empty.
6. Deploy.

Do not upload only the ZIP file to GitHub. The ZIP must be extracted first, and the `assets` directory must appear in the repository beside `index.html`.

## Local preview

Run a static server from this directory and open the displayed local address.

```powershell
python -m http.server 8080
```

## Checkout and analytics

- Basic and Complete Edition buttons open their respective Hotmart checkouts.
- Meta Pixel `4597099413945187` records `PageView` and `InitiateCheckout` events.
