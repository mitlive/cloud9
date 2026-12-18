# Cloud9

Digital tools for the Philippine Honorary Consulate in Perth, Western Australia.

Cloud9 is the name for all the consulate's digital work: website, booking dashboard, check-in, phone line and public tools. This repo holds the parts that run as simple web pages.

## What is in this repo

| Folder | What it is | Status |
|---|---|---|
| `qrscanner/` | QR check-in scanner. Staff scan a visitor's booking QR code with a phone or webcam, and the visitor is marked as present on the booking dashboard. | Live: https://mitlive.github.io/cloud9/qrscanner/ |
| `servicescalculator/` | Public service guide: find the right service, see what to bring, work out the fee, and prepare an appointment pack. | In progress |
| `kasamabot/` | Kasabot (short for Kasama Bot): a privacy-first front-desk assistant for the consulate kiosk. | In progress |

## How it is hosted

Everything here is static HTML, CSS and JavaScript. There is no server. GitHub Pages publishes each folder at:

`https://mitlive.github.io/cloud9/<folder>/`

To change something, edit the file and commit to `main`. The page updates within a few minutes.

## Rules for this repo

- The repo is public. Do not commit passwords, keys, or any visitor or booking data.
- Fees and requirements shown in public tools must be confirmed by the consulate first.
- Keep the wording plain and short. Many visitors read this on a phone.

## Contact

Philippine Honorary Consulate, Perth  
Unit 1, 160 Burswood Road, Burswood WA 6100  
https://philconsulateperth.com
