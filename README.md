# IHS Check Library: offline iPad prototype

Prototype, 2 Dec 2026. Built from OM Part L Issue 02 FOOP draft (Appendices A to D, Section 9 codes).

## What's in this folder
- `index.html`: the whole app (one file, no internet needed once installed)
- `jspdf.umd.min.js`: the PDF tool (jsPDF 2.5.1), kept locally so PDFs work offline
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: what lets Safari save it to the home screen and run it offline

## Putting it on the iPad
An iPad can only install an offline web app from an **https web address**. Opening `index.html` from the Files app will not run it. So the folder has to be put on a web host once:
1. Upload this folder to any static https host (for example GitHub Pages, Netlify, or an IHS web server if IT allow it).
2. On the iPad, open the address in **Safari**, tap Share, then **Add to Home Screen**.
3. Open it once from the home screen while online. After that it works with no signal.

## Sign-in
The installed app asks for an IHS access code once per iPad (kept for 180 days, works offline after that). Only a salted hash of the code is in `index.html`. Ask Claude to change the code, or replace SALT/HASH in the sign-in script.
This stops casual use only. The repository is public, so the app code and check content can be read on GitHub without the code. No check data is ever on GitHub.

## Where the data goes
- Everything is stored on that iPad only (Safari storage for the home-screen app). Nothing is sent anywhere.
- Every check ends with a PDF (Create PDF on the review screen). FOOP PDFs are confidential observation forms handled under Part L Section 6, not uploaded as training records.
- Export from the app (JSON for a full record, CSV for analysis) through the iPad share sheet: Save to Files, AirDrop, or email.
- FOOP records keep the month only. No dates, times, names or registrations are stored, and text boxes warn when something looks like a registration, date or name.
- Deleting the app from the home screen deletes its data. Export first.

## Adding a new check
Checks are data in the `CHECKS` list near the top of the script in `index.html`. Each check has sections; each section is `fields`, `worksheet` (repeatable rows such as threats/errors) or `ratings` (marker grid). Copy an existing check and edit it. After any change, bump `VERSION` in `sw.js` so installed iPads pick up the update.

## Line check, OPC and general emergency check
Built from IHS-ITC-014 Offshore Line Check, IHS-ITC-016 Operator Proficiency Check and IHS-ITC-003 General Emergency Check (Iss 01 Rev 00, 01 MAY 2023): same header fields, elements, required grade 3 and the 1 to 5 grading system, with each element's standard viewable in the app. Candidate and check pilot sign on the iPad. At the end, "Create PDF" makes an A4 PDF of the completed form (grades, comments, signatures), named like `LC_AW139_Name_2026-12-02.pdf`, to save to Files and upload to Centrik.
These checks record the candidate's name and ARN as the paper form does. Only FOOP is de-identified.
