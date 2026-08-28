# images-and-logos

Public repo for hosting images and logos that scripts and other tools need to reference by direct URL (icons for dialog windows, notification badges, etc.).

## Usage

Upload an image anywhere in this repo, then reference it in a script using the raw content URL:

```
https://raw.githubusercontent.com/Bridgeable-Inc/images-and-logos/<branch>/<path-to-file>
```

For example, an image at `icons/example.png` on the `main` branch would be:

```
https://raw.githubusercontent.com/Bridgeable-Inc/images-and-logos/main/icons/example.png
```

## Notes

- This repo is public by design, so its contents are reachable without authentication. Only upload images that are fine to be publicly visible, nothing sensitive or internal-only.
- Prefer square, reasonably-sized PNGs for icons used in swiftDialog windows (512x512 has worked well).
- Keep filenames descriptive (e.g., `bridgeable-icon-512.png`) since raw GitHub URLs are the only "label" these files get once referenced from a script.
