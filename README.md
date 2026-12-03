# Pebblefield – No Ads! — support & privacy

Public host for the two pages App Store Connect requires:

- <https://benjamin-mogensen.github.io/pebblefield-site/support.html>
- <https://benjamin-mogensen.github.io/pebblefield-site/privacy.html>

Static site (no build step), served by GitHub Pages from `main` at `/`
(repo `benjamin-mogensen/pebblefield-site`, formerly `pebblefield-site`).

Source of truth for the wording lives in the private `PebblefieldNoAds` repo:
`Documentation/PRIVACY_POLICY.md`, `Documentation/APP_STORE.md` and the Credits screen.
Update both when the app's behaviour changes.

## Files

| File | Purpose |
|---|---|
| `index.html` | Landing page: icon, short description, screenshots, links |
| `support.html` | App Store "Support URL" — contact + FAQ |
| `privacy.html` | App Store "Privacy Policy URL" |
| `images/` | Icon and app screenshots used by the landing page |

## Deploying

```bash
git add -A && git commit -m "doc: update support page"
git push
```

GitHub Pages rebuilds automatically from `main`.
