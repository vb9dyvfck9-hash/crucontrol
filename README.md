# CruControl website

The public pages for the CruControl app, published with GitHub Pages:

- `index.html`: home and support page (use its address as the App Store **Support URL**)
- `privacy/index.html`: privacy policy (use its address as the **Privacy Policy URL**)

This repository must hold only these pages. The app's code stays in the private CellarBook repository.

## Before publishing

Replace every `[YOUR NAME]` and `[CONTACT EMAIL]`:

    grep -rn "\[YOUR NAME\]\|\[CONTACT EMAIL\]" --include=*.html .

## Publishing

1. On github.com, create a new **public** repository named `crucontrol`, with no README.
2. Push this folder to it:

       git remote add origin https://github.com/<your-username>/crucontrol.git
       git push -u origin main

3. In the repository, open **Settings › Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute or two the pages are at:
   - `https://<your-username>.github.io/crucontrol/`
   - `https://<your-username>.github.io/crucontrol/privacy/`

## Updating the policy

Edit `privacy/index.html`, change the "Last updated" date, commit and push. The draft in the CellarBook repository (`docs/privacy-policy.html`) now just points here.
