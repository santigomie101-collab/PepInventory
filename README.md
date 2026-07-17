# Peptide Therapeutics Guide

A static, informational website for clinic patients covering the peptide therapies offered,
including mechanism of action, general dosing reference ranges, administration guidance, and
stacking recommendations.

## Publishing on GitHub Pages

1. Create a new GitHub repository (e.g. `peptide-guide`).
2. Copy everything inside this `site/` folder into the repository root (or into a `/docs` folder).
3. Push to GitHub.
4. In the repo, go to **Settings > Pages**, set the source branch to `main` and the folder to `/`
   (or `/docs` if you used that folder).
5. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## Structure

- `index.html` — home page with category-grouped peptide directory
- `stacking.html` — combination/stacking guidance
- `disclaimer.html` — full medical/legal disclaimer (linked in the banner on every page)
- `style.css` — shared styling
- one HTML page per peptide/blend

## Before publishing

Have this content reviewed by your compliance/legal team. Dosing information is written as general
educational reference, not prescriptive instruction, but you are responsible for ensuring the final
content meets applicable state telehealth, compounding, and advertising regulations before it goes
live to patients.
