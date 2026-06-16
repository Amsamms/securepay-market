# SecurePay Market

A self-contained, fully interactive B2C storefront built as a single `index.html` (inline CSS + vanilla JS, Google Fonts only, no backend).

Part of a 10-site set demonstrating Chapter 8 (E-Commerce Systems). This site focuses on secure electronic payment processes.

## What it demonstrates
- Web payment process: shopping cart, credit card payment, electronic funds transfer (EFT)
- Securing payments: encryption customer to merchant and customer to bank
- Card validation with the Luhn algorithm and card-type detection
- Tokenisation: sensitive card data taken offline, only a token retained

## Run
Open `index.html` in any browser, or serve the folder over HTTP. No build step.

## Deploy
Push to a GitHub repo with Pages enabled (main branch, root). The `.nojekyll` file is included.
