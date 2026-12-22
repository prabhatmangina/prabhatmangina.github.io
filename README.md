# Prabhat Mangina — personal research website

A dependency-free, static HTML website. It does not require Node.js, Jekyll, a server, or a build step. CSS and the small optional theme script live in index.html, so editing and previewing can be done in one file.

## Preview locally

Double-click index.html. Alternatively, from this directory run:

    python3 -m http.server 8000

Open http://localhost:8000 in your browser.

## Publish with GitHub Pages

1. Sign in to GitHub. Your resume lists the username **Diamondterritory**; confirm it is still the one you use.
2. Create a new public repository named **Diamondterritory.github.io** (replace the username if necessary). If the repository already exists, back up its content and integrate these files rather than overwriting it.
3. Extract this ZIP and upload the contents of the extracted folder to the repository root: index.html, README.md, .nojekyll, and the assets folder containing the one-page resume PDF. Do not upload the enclosing folder. You can drag and drop the files via Add file → Upload files. If your file picker hides .nojekyll, use your terminal or create the empty file through GitHub.
4. Commit the upload to the default branch (typically main).
5. In Settings → Pages, choose Deploy from a branch, select main and /(root), and save.
6. Wait for the deployment to complete. The Pages settings screen will display your live URL, expected to be https://diamondterritory.github.io/.

Official instructions: https://docs.github.com/en/pages/quickstart

### Alternatively, use Git from a terminal

After creating an empty repository on GitHub, run from the extracted folder:

    git init
    git add index.html README.md .nojekyll assets
    git commit -m "Create academic research website"
    git branch -M main
    git remote add origin https://github.com/Diamondterritory/Diamondterritory.github.io.git
    git push -u origin main

Then follow steps 5–6 above. Each new commit to the publishing branch triggers an update. GitHub may ask you to authenticate.

## Customize

- **About:** Edit the hero and professional/education sidebar.
- **Experience:** Update the standalone employment section above selected research.
- **Research:** Update each project article with a verified public paper, preprint, technical report, or repository when available. Never link internal material without permission.
- **Interests:** Edit the research questions so they reflect your own priorities.
- **Writing:** Replace the explicitly planned topics with links to actual authored notes once written. No articles or publications are claimed.
- **CV:** Edit the concise on-page CV. The Download resume button downloads the original one-page resume in the assets folder. To update it, replace that PDF with your new one-page resume, using the same filename, or update both download links in index.html. The on-page CV remains a separate summary.
- **Contact:** The GitHub, LinkedIn, and email are taken from the master resume. Review them before making the website public.
- **Appearance:** Modify CSS variables at the top of index.html for colors, fonts, and spacing. The site uses system and serif fonts and needs no external assets.
- **Photo:** No profile photo was supplied. If desired, add an approved image with descriptive alt text.

## Before publishing

The content is based on the December 2026 master resume and earlier research interests. Review project descriptions and reported results for accuracy and employer disclosure approval. Internal operational figures and personal phone number are intentionally omitted from the on-page content. The original downloadable resume is included unchanged; check its contact details and employer-related figures before making the website public. Research interest questions and planned writing topics are suggested editorial content, not claimed publications. Verify current job title and dates, and remove or revise anything you do not want public. Check all contact links. This package does not itself create or publish a GitHub repository.

