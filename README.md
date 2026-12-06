# David E. White Plumbing: static copy

Static HTML export made from the WordPress backup dated December 10, 2025. It contains no PHP and no database.

## Preview locally

```powershell
python -m http.server 8000
```

Then open http://localhost:8000.

## Differences from the WordPress site

- Forms are turned off and show a notice when submitted.
- Pages are marked `noindex` so search engines skip this copy.
- The Google Maps API key was removed, so maps do not load.
- Third-party embeds (reviews, booking) still load from their own services. A booking sent through the embed would reach the real account.
- WordPress search, login and editing do not exist in a static site.
