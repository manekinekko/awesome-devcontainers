# Contribution Guidelines

Please note that this project is released with a [Contributor Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project you agree to abide by its terms.

## Adding a new resource to this list

If you have something awesome to contribute to this list, this is how you do it (You'll need a [GitHub account](https://github.com/join)):

1. Access the awesome list's GitHub page: https://github.com/manekinekko/awesome-devcontainers
1. Edit the [`README.md`](https://github.com/manekinekko/awesome-devcontainers/edit/main/README.md) file.
1. You can start editing the text of the file in the in-browser editor.
   > Make sure you follow guidelines above. You can use [GitHub Flavored Markdown](https://help.github.com/articles/github-flavored-markdown/).
3. Say why you're proposing the changes, and then click on "Propose file change".
4. Submit the [pull request](https://help.github.com/articles/using-pull-requests/).

## Updating your Pull Request

Sometimes, a maintainer of an awesome list will ask you to edit your Pull Request before it is included. This is normally due to spelling errors or because your PR didn't match the awesome-* list guidelines.

[Here](https://github.com/RichardLitt/knowledge/blob/master/github/amending-a-commit-guide.md) is a write up on how to change a Pull Request, and the different ways you can do that.

## Deploying the website

Cloudflare Workers and GitHub Pages publish only `dist/`. The two deployments run independently.

### Cloudflare Workers

To publish [awesome-devcontainers.wassim.dev](https://awesome-devcontainers.wassim.dev/) with [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/), use Node.js 22.19 or newer. From the repository root, run:

```sh
npm run deploy
```

If prompted, sign in to the Cloudflare account that manages `wassim.dev`. Wrangler runs `npm run build` before uploading. Cloudflare manages DNS and HTTPS for the custom domain in [`wrangler.jsonc`](wrangler.jsonc).

Run `npm run deploy -- --dry-run` to build without uploading.

### GitHub Pages

In the repository's **Settings > Pages > Build and deployment**, select **GitHub Actions** as the source. The [Pages workflow](.github/workflows/pages.yml) builds and deploys the site when relevant changes reach `main`. Pull requests build and test the site without deploying it. You can also run the workflow manually from the Actions tab on `main`.

GitHub Pages publishes the site at <https://manekinekko.github.io/awesome-devcontainers/>. All local navigation is relative, so the site also supports a custom domain.
