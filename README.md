# SOFT Blackjack support

Static support and privacy site for the SOFT Blackjack iOS app. It is plain HTML and CSS, with no build step, backend, analytics, or cookies set by the site.

GitHub Pages serves this repository from the `main` branch, root directory.

## Pages

| Page | File | URL |
| --- | --- | --- |
| Home | `index.html` | https://abfortugno.github.io/soft-blackjack-support/ |
| Privacy Policy | `privacy.html` | https://abfortugno.github.io/soft-blackjack-support/privacy.html |
| Support | `support.html` | https://abfortugno.github.io/soft-blackjack-support/support.html |

Links and assets are relative, so the site works in the `/soft-blackjack-support/` subdirectory. `.nojekyll` tells GitHub Pages to publish the files as they are, without running Jekyll.

Support email: [abfortugno@gmail.com](mailto:abfortugno@gmail.com).

## Preview locally

From this directory:

```powershell
python -m http.server 8080
```

Open http://127.0.0.1:8080/ and check `privacy.html` and `support.html`. Opening `index.html` directly in a browser also works, because nothing depends on a server.

## Publish

These commands are for after you have reviewed the site. They commit the support site and push `main`. They do not touch any other repository.

```powershell
git add index.html privacy.html support.html styles.css README.md .nojekyll icon.png
git commit -m "Add the SOFT Blackjack support and privacy site."
git push origin main
```

Then turn on GitHub Pages if it is not already enabled:

1. Open https://github.com/abfortugno/soft-blackjack-support/settings/pages
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`, then save.

The first deployment can take a minute. The public URLs are the three addresses in the table above.
