# Publish your live GitHub profile

This package is for the **public** GitHub profile repository:

`https://github.com/abubakkarsajiddev/abubakkarsajiddev`

1. Create a public repository named **abubakkarsajiddev** in the **abubakkarsajiddev** account if it does not exist. Initialize it with a README.
2. Replace its root `README.md` with the file from this package.
3. Create `.github/workflows/snake.yml` in that same repository and paste the provided workflow.
4. Open **Repository Settings > Actions > General > Workflow permissions** and ensure **Read and write permissions** are permitted if your repository settings require it. The workflow itself also requests `contents: write`.
5. Open **Actions > Update contribution snake > Run workflow** to generate the two SVGs and publish the `output` branch. Alternatively, wait for the scheduled run.
6. Refresh your GitHub profile after the action succeeds. GitHub may cache images for a while.

## What updates automatically?

- Profile view badge, follower badge, and star badge: third-party badge services, with their own caches.
- GitHub stats and top languages: public repo data via GitHub Readme Stats; typically cached and may hit provider rate limits.
- GitHub streak: fetched through a third-party streak widget.
- Activity graph: refreshed through GitHub Readme Activity Graph.
- Snake: regenerated daily by GitHub Actions. Initial SVG URLs will be missing until the first successful run.
- Trophies: third-party widget based on public account activity. Availability can vary.

The README uses **abubakkarsajiddev**, not the previous username. All third-party cards require external services; none of their uptime or refresh intervals can be guaranteed. Repository language stats describe public repository contents, not professional proficiency.

## Troubleshooting

- **Snake missing:** confirm the Actions run succeeded, then check the `output` branch and permissions. The workflow is not active until pushed to GitHub.
- **Stats show an error:** the public API is rate limited; retry later or self-host the stats generator if you need a higher-availability solution.
- **Dark/light image doesn't change:** GitHub's media preference and image CDN cache can affect the preview.
- **Profile not visible:** the public repo must have exactly the same name as the GitHub username and the README must be in the repository root.
