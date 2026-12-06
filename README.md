# Gatherly starter website

This is the first frontend prototype for Gatherly, an elegant QR event photo/video sharing service.

## Run it
1. Unzip the folder.
2. Open `index.html` in a modern browser.
3. Try the guest upload preview by selecting image/video files.

## Important prototype limitation
The upload interaction is local-only. It previews selected files in the browser and does NOT upload, store, share, or retain them. There is no live QR code, account system, payment system, or private gallery backend yet.

## First practical setup
1. Create a GitHub account: https://github.com/
2. Create a Cloudflare account: https://dash.cloudflare.com/
3. Create a GitHub repository named `gatherly`.
4. Upload `index.html` to the repository.
5. In Cloudflare, create a Pages project and connect the GitHub repository.
6. Deploy the static site using the root directory and no build command.
7. Use the temporary `*.pages.dev` address for testing. Do not advertise it as a production service yet.

## Next development milestone
Add:
- Cloudflare Worker API
- Private Cloudflare R2 bucket
- Cloudflare D1 database
- Host authentication
- Event creation and unique event IDs
- Short-lived signed upload URLs
- Private gallery authorization and expiring download links
- Upload size/type limits, abuse controls, retention and deletion workflows

Do not put R2 credentials, API tokens, or secrets in browser JavaScript or commit them to GitHub.
