# Dillan Klug | Mechanical Engineering Portfolio

A static, responsive portfolio for GitHub Pages. No build step, Node.js, frameworks, server, or paid hosting required.

## Start here

1. Unzip the archive.
2. Open your existing GitHub Pages repository folder (in GitHub Desktop, use Repository > Show in Explorer).
3. Copy the **contents** of the ZIP into the repository root, not the ZIP itself or an extra parent folder. The existing root-level index.html may be replaced. Keep any existing Git configuration (.git directory).
4. Open the repository folder in Visual Studio Code. To preview locally, open index.html in a browser or run Live Server.
5. In GitHub Desktop, review the changes, enter a commit message (e.g. "Build engineering portfolio"), commit to main, and push origin.
6. Confirm GitHub Pages publishes from main / (root), then open your site.

The CNAME file assumes your chosen custom domain is dillanklug.com. Only use it if that is your own domain configured in repository Settings > Pages. Preserve your existing CNAME if you already use another domain.

## Files

- index.html: portfolio homepage, project summaries, experience, education, skills, certificates, contact
- aero-pendulum.html: full controls project case study
- style.css: shared responsive visual design
- script.js: accessible mobile menu and footer year
- assets/images/: real figures extracted from the MECH 350 team report
- assets/documents/: original supplied resume and MathWorks course completion certificates
- assets/favicon.svg: custom DK monogram
- CNAME: GitHub Pages custom domain
- .nojekyll: serve files as static HTML

## Before publishing

- Review the resume PDF; it is included unmodified and contains the phone number and email listed in the original. Remove or redact any details you do not want public.
- Review all experience/project descriptions and confirm you are permitted to publicly share team project figures and employer/client names. The full team report itself is not included. The case study credits the original authors.
- The case study presents values reported in the course project, not new independently verified experiments. Project photographs were not supplied for the statue or sloth bear feeder, so those entries use descriptive text rather than fabricated imagery.
- Confirm the LinkedIn and email links, custom domain, current role, and graduation date.
- Add original photos of your other projects later if desired.

## Editing

Text and sections are in the HTML files. Adjust colors in the variables at the top of style.css. Replace files in assets/documents to update the resume or certificates, keeping their filenames or updating the corresponding links.

All images and documents are local files; no external libraries or tracking scripts are required.
