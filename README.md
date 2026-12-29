# Garana Avatar Changer – Web Preview

This is a static Cloudflare Pages / GitHub Pages website.

## Current features
- Mobile-friendly dark interface with supplied logo.
- Select an image locally in the browser.
- Center-crop to square and export PNG 512x512.
- Image processing stays in the browser; no upload is performed.

## Not included yet
Direct Garena login/avatar changing is intentionally not implemented. It requires a separately reviewed backend and a verified, safe authentication flow. Do not collect or enter Garena passwords in this preview.

## Deploy
Upload `index.html` and `logo.jpg` to the root of the GitHub repository, then connect that repository to Cloudflare Pages using the static-site preset / no build command and output directory `/` (or leave build settings empty if prompted).
