# A little surprise

A responsive static website with no build step or external dependencies.

## Website files

- `index.html` is the page to publish.
- `stickers/sticker-1.png` through `stickers/sticker-5.png` are the scattered pictures. Replace them with images using the same filenames.
- `music/background.mp3` is the background song. It starts when the visitor presses the button and loops. Browsers require that click before they allow audio playback.

Keep the `stickers` and `music` folders beside `index.html`; the page uses relative paths to load their files.

## Publish with GitHub Pages

1. Create a GitHub repository and upload `index.html`, `stickers/`, and `music/`. You can include this README and `.gitignore` too. Do not upload `.vscode/` or the unused `loveyou` file.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/(root)` folder, then save.
5. Once deployment finishes, GitHub will show the website URL in the Pages settings.

## Before publishing

A public repository and its GitHub Pages site make the page, messages, pictures, and song publicly accessible. Only publish media you own or have permission to share.
