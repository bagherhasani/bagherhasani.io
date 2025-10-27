# Hi, this is my personal website!

My name is Ji Yuan "Steven" Feng, I am a robotics engineer at NVIDIA, building the next generation simulation platforms for training and deploying sophisticated robots.

This repo contains the source code to my personal website.

Checkout my site at: https://stevenf7.github.io/

## Development

To install dependencies:
```bash
npm install
```

To run it locally:
```bash
npm start
```

To build for production:
```bash
npm run build
```

## Deployment

This site is automatically deployed using GitHub Actions. When you push to the `production` branch, it will:

1. Build the Gatsby site
2. Deploy to GitHub Pages
3. Update your live site

## Quality Assurance

### Pull Request Checks
Every Pull Request automatically triggers a build check to ensure:
- Dependencies install correctly
- Gatsby builds successfully
- No breaking changes are introduced

## Deployment for Forked Repositories

If you have forked this repository, the `npm run deploy` command will likely fail due to authentication issues. To deploy your version of the site, follow these steps:

1.  Ensure your code is on a branch (e.g., `main` or `develop`).
2.  Create a new branch named `production` from your development branch.
3.  Push the `production` branch to your forked repository on GitHub.
4.  This will trigger the GitHub Action defined in `.github/workflows/deploy.yml`, which will build and deploy the site to your GitHub Pages.
