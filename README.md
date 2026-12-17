# 3D Model Viewer

A static website prepared for GitHub Pages. The original HTML has been preserved as `index.html` without changing its contents.

## Publish with GitHub Pages

1. Create a new repository on GitHub.
2. Upload **all files in this folder** to the repository's root:
   - `index.html`
   - `.nojekyll`
   - `README.md`
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then click **Save**.
6. Wait for GitHub Pages to finish deploying. Your site URL will appear in the Pages settings.

## Notes

- The 3D model data is embedded in the original HTML.
- Three.js and its controls/loaders are loaded from jsDelivr, so visitors need an internet connection for those CDN resources.
- No build command or package installation is required.
