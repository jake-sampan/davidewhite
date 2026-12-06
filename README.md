# David E. White Plumbing: static copy

Static HTML export made from the WordPress backup dated December 10, 2025. It contains no PHP and no database.

## Preview locally

```powershell
python -m http.server 8000
```

Then open http://localhost:8000.

## Differences from the WordPress site

- Forms are turned off and show a notice when submitted.
- Every page shows a small "Static preview copy" label.
- Pages are marked `noindex` so search engines skip this copy.
- The Google Maps API key was removed, so maps do not load.
- The online booking embed is turned off. Review and map widgets from third parties still load from their own services.
- WordPress search, login and editing do not exist in a static site.
