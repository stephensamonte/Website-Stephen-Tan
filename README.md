# Website-Stephen-Tan

This is my personal website. This is where I show case projects I have or am working on. 

URL to deployed website:
- https://stephent.dev/

## Notes

- This website isn't perfect. There's only so much one person can do. Early on I opted to use a template as a base so that I don't have to waste so much time making it look good for different devices.
- The site is served from GitHub Pages on the custom domain stephent.dev (CNAME in `docs/CNAME`).
- The old Firebase hosting (stephen-tan-website.web.app) is scheduled for decommission — see [FIREBASE-DECOMMISSION.md](FIREBASE-DECOMMISSION.md). It still serves an outdated 2021 version of this site until then.
- This website replaces my first website: https://sites.google.com/site/stephensamontetan/ 

## Environment 

- This website is primarily being edited on Windows Visual Studio Code: https://code.visualstudio.com/

## Deploying Website

This site is served by GitHub Pages from the `docs/` folder on the `main` branch.

1. Commit changes to `docs/` on `main` and push.
2. GitHub Pages rebuilds automatically; confirm the build at https://github.com/stephensamonte/Website-Stephen-Tan/deployments/activity_log.

The previous Firebase hosting path (`firebase deploy`) is retired; see [FIREBASE-DECOMMISSION.md](FIREBASE-DECOMMISSION.md).

## References

- Initial Project Template Design From: https://html5up.net/
- Project is hosted on GitHub Pages: https://pages.github.com/

## Journal

- 2019.01.07 Updated readme.md to include Reference and Journal section
- 2019.01.12 Added Computer Science Overview Page
- 2019.06.13.2019 Added VT Research 2019 & Innovate Superlatives Other.html
- 2019.07.17 Added Page for personal server & removed unused code
- 2019.07.24 Update server-personal.html
- 2020.03.22 Added Virginia Tech AutoDrive to Website
- 2020.03.26 Added Virtual University Project
- 2020.03.28 Added Clifton Strengths to About Page
- 2020.04.30 Added Programming Languages I have been exposed to
- 2021-02-23 Added 2020 GitHub Contributions Image
- 2021-04-09
  - Added alternative link to website
  - Added `Deploying Website` section
  - Updated markdown syntax
- 2023-01-07
  - Moved Hosting from Firebase to GitHub Pages
  - Added custom domain stephent.dev
- 2026-12-10
  - Updated README: deploy target is GitHub Pages (stephent.dev), Firebase hosting marked for decommission
  - Added FIREBASE-DECOMMISSION.md checklist
  - Tagged CaughtUp links with UTM params (utm_source=stephent.dev&utm_medium=referral) for referral tracking
