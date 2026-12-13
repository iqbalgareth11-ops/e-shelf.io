# E-Shelf: publish with scanning

You need: a GitHub account, a free Cloudflare account, and an Anthropic API key.

## 1. Anthropic API key
1. Go to console.anthropic.com, create an API key and copy it.
2. In Settings > Limits, set a monthly spend limit so a runaway bill is impossible.

## 2. Cloudflare Worker (keeps the key secret)
1. Cloudflare dashboard > Workers & Pages > Create > Create Worker. Name it e.g. eshelf-scan, then Deploy.
2. Click Edit code, replace everything with the contents of worker.js, then Deploy.
3. Settings > Variables and Secrets, add:
   - ANTHROPIC_API_KEY = your key (type: Secret)
   - ALLOWED_ORIGIN = https://YOURUSERNAME.github.io   (no trailing slash, no path)
   - MODEL = claude-sonnet-5-5   (optional)
4. Copy your Worker URL, like https://eshelf-scan.yourname.workers.dev

## 3. Connect the page
Open index.html in a text editor and replace the API_URL line near the top of the script:
var API_URL="https://eshelf-scan.yourname.workers.dev";

## 4. GitHub Pages
1. New public repository, e.g. e-shelf.
2. Upload index.html (Add file > Upload files) and commit.
3. Settings > Pages > Deploy from a branch > main / (root) > Save.
4. Your site: https://YOURUSERNAME.github.io/e-shelf/

If you use a custom domain, add it to ALLOWED_ORIGIN too (comma separated).
Make your QR code from the final site address.
