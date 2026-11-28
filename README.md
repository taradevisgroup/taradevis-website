# Tara Devi’s Group website

Responsive static website rebuilt from the supplied final merged website content, in its requested page-flow order. The existing blue-and-white theme, Cormorant/Manrope fonts, logo, supplied project photographs, HubSpot enquiry integration and external Enclave link are retained.

## Page order

Hero → Welcome and film area → Philosophy → A quieter pace → Our promises → Projects → Our community → Hospitality and rental-use objectives → Approved-plans transparency → Our story → Vision → Leadership → Careers → Contact → Footer → Privacy notice.

Leadership is grouped into **Board of Directors** (Ajit Agnihotri, Shubhendu Mishra, Mayank Sharma) and **Senior Executives** (Aadhya Shukla, Digvijay Jamwal, Azal Ghosh). Profiles use initials because portraits were not supplied.

The supplied copy’s project-status statements and qualification language are included. Downtown Kufri is presented as planned, with no booking or interest button. Rental and appreciation language is accompanied by the supplied objectives/eligibility qualification and footer disclaimer.

## Welcome film

No final video URL accompanied the content. The film area therefore shows a clearly labelled coming-soon poster, with no active playback button.

To activate it, add an HTTPS YouTube, Vimeo, or direct MP4/WebM/Ogg URL to `data-video-url` on `#welcome-film` in `index.html`. `script.js` creates the player and reveals the **Watch the welcome film** link. If using an external video provider, update the privacy notice to describe that provider’s processing.

## Enquiries and project links

- Enclave’s **Discover Enclave** link opens https://www.taradevis.com/ in the same tab.
- **Plan a visit** buttons and the header’s **Get in touch** button lead to `#enquiry-form`.
- HubSpot region: `na2`; portal ID: `248005545`; form ID: `246d4822-f5ae-4e5f-86f1-abfcca5d1de2`.
- HubSpot manages fields, validation, consent settings, submission and success behavior. No API key is needed for the public embed.
- The existing `HubSpotFormsV4` interest mapping is retained: website **Tara Devi Enclave** maps to the CRM option **Tara Devis Enclave**, with **Downtown Kufri** and **General enquiry** also supported. Project and enquiry intent are passed as extra submission metadata.
- Phone/WhatsApp: +91 98711 77761. Careers: careers@taradevis.com.

## Edit and publish

- `index.html`: all visitor-facing copy, links, film URL and HubSpot embed.
- `styles.css`: existing brand styles plus responsive page-flow and leadership layouts.
- `script.js`: mobile navigation, HubSpot preselection, privacy dialog and optional welcome-film player.
- `assets/`: self-hosted photographs, emblem, fonts and font licenses.

No build or package installation is required. Preview with `python3 -m http.server 3000` from this directory. GitHub Pages serves the `main` branch root at https://taradevisgroup.github.io/taradevis-website/.

## Content and assets

Visitor-facing copy follows the latest supplied “TARA DEVI’S GROUP — Website Content” document. Its source labels, draft metadata and editorial review checklist are not displayed on the website.

The hero is a generated landscape illustration. Residence and Kufri images were supplied by the owner. The story mountain photograph and forest photograph are retained from the original supplied reference ([mountain source](https://images.unsplash.com/photo-1464822759023-fed622ff2c3b), [forest source](https://images.unsplash.com/photo-1448375240586-882707db888b)). Cormorant Garamond and Manrope font licenses remain in `assets/`.

## Verification

Checks cover supplied-copy coverage, section order, all six leadership profiles, responsive layouts, links, image integrity, accessibility references and HubSpot rendering/preselection. Form checks do not create test leads.
