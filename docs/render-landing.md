# LibriVine landing page

A standalone, buildless product page. Open `site/index.html` directly for a preview. It contains no analytics, external fonts or application data.

## Render test

1. Commit `site/` to the repo or branch chosen for the landing page.
2. In Render, choose **New > Static Site** and select that repo and branch. If connecting GitHub, grant access to only the repository needed.
3. Leave **Build Command** blank if allowed (use `echo "No build required"` if the form requires one), leave **Root Directory** blank and set **Publish Directory** to `site`.
4. Check the assigned `onrender.com` URL before adding any custom domain. The static page and a later app demo are separate services.

See [Render Static Sites](https://render.com/docs/static-sites). Stay on Hobby and do not add a payment method if avoiding overage charges is the priority; see [Render's free limits](https://render.com/docs/free).

## Before launch

- Replace the private-repo notice and release status when the repo is ready for visitors. Do not change repo visibility just to deploy this page.
- Confirm the app's supported formats and targets. Add tested install, update and deployment commands only after verifying them against the release.
- Replace the illustrative reader with an actual screenshot that uses sample books and notes.
- Test the GitHub link from a signed-out browser before moving the static site to librivine.app.
