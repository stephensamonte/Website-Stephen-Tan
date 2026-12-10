# Firebase Hosting Decommission Checklist

Tracked by issue #14 ("Move hosting to GitHub Pages hosting"). The GitHub Pages
half is done — the site is live at https://stephent.dev/ from `main/docs`
(CNAME in `docs/CNAME`, Pages build status "built" as of 2026-12-10). The
remaining work is retiring the old Firebase hosting.

## Why this matters

`https://stephen-tan-website.web.app/` was verified still serving on
2026-12-10, and it serves the **2021-era version** of the site:

- "college student at Virginia Tech" bio (Stephen is a Microsoft software engineer)
- links to the dead `caughtup-app.com` domain instead of `caughtup.app`
- an old Google Drive resume link

Two live versions of the personal site is a brand/consistency problem, since
resumes, LinkedIn, and GitHub profiles may still point at the Firebase URL.

## Steps (require Firebase console access)

1. **Confirm the Firebase project scope.** Sign in at https://console.firebase.google.com
   and find the project behind `stephen-tan-website.web.app` (project ID is
   likely `stephen-tan-website`; the local `.firebaserc`/`firebase.json` were
   removed from the repo in commit "Remove tracked IDE/Firebase cruft", so the
   console is the source of truth).
2. **Check the project isn't used for anything else** (Firestore, Cloud
   Functions, Auth, Analytics, other hosting channels) before deleting
   anything. The CaughtUp backend lives in a separate project
   (Cloud-Functions-CaughtUp) — do not touch it.
3. **Check for inbound links** to `stephen-tan-website.web.app` /
   `stephen-tan-website.firebaseapp.com`: old resumes (OneDrive/Google Drive),
   LinkedIn "websites", GitHub profile README/bio, older blog posts. Update
   them to `https://stephent.dev/` where possible.
4. **Delete the hosting site**: Firebase console → Hosting → select the site →
   delete the deployment(s). Optionally delete the whole Firebase project in
   project settings if step 2 confirmed nothing else uses it.
5. **Verify retirement**: `https://stephen-tan-website.web.app/` should return
   a 404 / hosting-not-configured page, and
   `https://stephen-tan-website.firebaseapp.com/` likewise.
6. **Close issue #14** with a note that Firebase hosting is decommissioned.

## Done when

- [ ] Firebase site deleted (or project deleted)
- [ ] Inbound links updated
- [ ] Old URLs return 404
- [ ] Issue #14 closed