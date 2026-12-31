# Biodata Studio — website (privacy, terms, support)

Static pages for GitHub Pages. Four files: index.html, privacy.html, terms.html, support.html.

## 1. Fill in the placeholders
Search for `[[` in all files. There are three placeholders:

- `[[DEVELOPER_NAME]]`  the legal name shown on the App Store (the account holder, or the company)
- `[[CONTACT_EMAIL]]`   a real, monitored email address
- `[[CITY]]`            the city whose courts should handle disputes (terms.html)

One command (run inside this folder; edit the three values first):

    sed -i '' -e 's/\[\[DEVELOPER_NAME\]\]/Your Name/g' \
              -e 's/\[\[CONTACT_EMAIL\]\]/you@example.com/g' \
              -e 's/\[\[CITY\]\]/Bengaluru/g' *.html

(On Linux, use `sed -i` without the empty quotes.) Then check nothing is left:

    grep -n '\[\[' *.html

## 2. Publish with GitHub Pages
1. Create a new **public** repository, for example `biodata-studio-site`.
2. Put the four .html files in the repository root and push to `main`.
3. Repository → Settings → Pages → Build and deployment → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)`. Save.
4. After a minute, the site is at https://USERNAME.github.io/biodata-studio-site/
   - Privacy: .../privacy.html
   - Terms: .../terms.html
   - Support: .../support.html

## 3. Use the URLs
- App Store Connect → App Information → Privacy Policy URL: .../privacy.html
- App Store Connect → version page → Support URL: .../support.html (Marketing URL can be the home page)
- The app's config file (Support, Privacy, Terms URLs) → same links, then rebuild.
- Open each URL on your phone before you submit. Apple checks that they load.

## Before you rely on the text
These are plain-language drafts, not legal advice. Have the policy checked against the final app build (no network calls, no analytics, no third-party SDKs) and consider a quick review by a lawyer.
