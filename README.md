# SWE-Lego Website

This is the website for the SWE-Lego project, hosted at https://swelego.github.io/

## Deployment Instructions

### 1. Create GitHub Repository

Create a new repository on GitHub named `swelego.github.io` (must match exactly for GitHub Pages).

### 2. Push to GitHub

```bash
# Add remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/swelego.github.io.git

# Push to GitHub
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on "Settings"
3. Scroll down to "Pages" section
4. Under "Source", select "Deploy from a branch"
5. Select "main" branch and "/ (root)" folder
6. Click "Save"

The website will be available at `https://swelego.github.io/` within a few minutes.

## Local Development

Simply open `index.html` in a web browser to preview the website locally.

## Notes

- The `Pangu-SWE-V1-26-01-13/` directory is excluded from git via `.gitignore`
- All figures are included in both `figures/` and `static/figures/` directories
- PDF files are embedded using object/embed tags for browser compatibility

