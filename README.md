# KE Andrews brand guidelines

A static web page: `index.html` plus the `assets/` and `downloads/` folders. All links are relative, so it needs no build step and runs from any web host, including GitHub Pages.

## Files

- `index.html`: the full page (Full Brand System, Brand Voice, Downloads)
- `assets/logos/`: logo images used on the page
- `downloads/`: files people download from the Downloads tab (fonts for Mac and PC, logos). Add the PowerPoint template here as `KEA-Presentation-Template.pptx`.

## Host on GitHub Pages

1. Create a repository on GitHub.
2. Upload the contents of this folder to the repository root, so `index.html` sits at the top level.
3. Go to Settings > Pages. Under Build and deployment, set Source to "Deploy from a branch", choose the `main` branch and the `/ (root)` folder, then Save.
4. After a minute the page is live at `https://<your-account>.github.io/<repository-name>/`.

## Updating

Replace a file in the repository (Add file > Upload files, or edit in Git). The site updates within a minute or two.

## Notes

- The fonts on the page load from Google Fonts, so viewers need an internet connection.
- A GitHub Pages site is public to anyone with the link. For access limited to your company, use GitHub Enterprise Cloud private Pages or host it on an internal server.
