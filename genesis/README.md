# Genesis Collective

Standalone static website at `genesis/index.html`. Open that file in a modern browser for local review. No build dependencies.

## Authentication and request flow
Visitors request static files from GitHub Pages over HTTPS. There is no application backend, login, session cookie, database, API credential or user access token in the Genesis page. The brief form is processed in browser memory; copying and downloads are local. Sharing invokes the browser sharing API or clipboard. The founder portfolio is a relative link.

The repository's existing `.github/workflows/pages.yml` deploys on main pushes or manual dispatch. Its GitHub Actions job is granted `contents: read`, `pages: write`, and `id-token: write`; checkout and Pages actions use GitHub-managed workflow credentials, and deployment uses an OIDC identity token. These are deployment credentials, not visitor credentials. No secrets are needed in site source. Keep future provider API keys server-side; use secure sessions and server-side authorization before implementing private workspaces.

## Review
This is a public-facing brand prototype, not a live research service. The research builder generates prompts only. No claims are verified by the site itself, no submissions are transmitted, and nothing is automatically published by the page. No partner claims or contact details are invented. Review wording, accessibility, browser behavior and GitHub Pages configuration before merging. A push to main may deploy the site automatically under the existing workflow.
