# Pluto Privacy Policy GitHub Pages site

This project hosts a simple static GitHub Pages page for the Pluto privacy policy.

## Files

- `index.html` - the published Pluto page
- `funnydroid/index.html` - the FunnyDroid privacy policy
- `funnydroid/licences/index.html` - FunnyDroid third-party notices
- `funnydroid/delete-account/index.html` - account deletion request page
- `styles.css` - shared page styling

## Publish on GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repository, open `Settings` → `Pages`.
3. Set the source to `Deploy from a branch`.
4. Choose the `main` branch and `/ (root)` folder.
5. Save.
6. GitHub will provide a live URL like:
   `https://<your-username>.github.io/<your-repository-name>/`

## Local preview

You can preview it locally with:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000> in your browser.
