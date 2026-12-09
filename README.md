# Coming-soon page

This folder is a ready-to-copy GitHub Pages site. It contains a standalone `index.html`; no build step, packages, or GitHub Actions workflow are required.

## Publish with GitHub Pages

1. Create a **public** GitHub repository for this static site. Keep it separate from the Flask app repository.
2. Copy the contents of this folder—not the enclosing `coming-soon` folder—into the root of the new repository. The repository root should contain `index.html`, `.nojekyll`, `README.md`, and the `images` folder.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and `/ (root)`, then save.
5. Wait for the Pages site URL to appear in the Pages settings. It will look like `https://OWNER.github.io/REPOSITORY/`.

## Add your image

Add your image to `images/coming-soon.jpg`. The page shows a decorative placeholder until that file exists. Keep the filename and path the same, or update the image path in `index.html`.

## Connect a custom domain

You need a registered domain and access to edit its DNS records at the registrar or DNS provider.

1. In **Settings → Pages → Custom domain**, enter the domain you want to use, such as `example.com` or `www.example.com`.
2. Add the DNS records GitHub Pages displays to your DNS provider. Use the records GitHub specifies for the chosen apex domain or subdomain; do not point the domain at your home IP.
3. Wait for DNS to propagate, then enable **Enforce HTTPS** in the Pages settings when it becomes available.

The GitHub Pages site is public. Do not put private information, credentials, or application secrets in this repository.

## Countdown date

The countdown in `index.html` targets December 27, 2026 at 00:00 CET. Update the date in the page if the launch date changes.
