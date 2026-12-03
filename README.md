# Portfolio

Hugo Academic portfolio at [pranav.dev](https://pranav.dev/).

## Local development

Install [Hugo Extended 0.60.1](https://github.com/gohugoio/hugo/releases/tag/v0.60.1). The macOS release is an Intel binary and runs through Rosetta on Apple silicon.

```sh
git submodule update --init --recursive
hugo server
```

Open `http://localhost:1313/`. Edit the profile in `content/authors/admin/_index.md` and the site-specific styles in `assets/scss/custom.scss`.

Skill logos are served locally from `static/img/skills/`. The Node.js icon comes from the [Node.js branding page](https://nodejs.org/en/about/branding). The other logos come from [Devicon v2.17.0](https://github.com/devicons/devicon/tree/v2.17.0).

## Production build

```sh
HUGO_ENV=production HUGO_ENABLEGITINFO=true hugo --gc --minify --baseURL https://pranav.dev/
```

Netlify publishes `public/` and supplies the base URL for production and previews in `netlify.toml`. Hugo Extended regenerates and fingerprints the stylesheet on each clean build. Keep `public/` and `resources/_gen/` out of Git.

On Apple silicon, put Homebrew Git on `PATH` before running the production command. The archived Intel Hugo binary can fail to launch the Git shim at `/usr/bin/git` when it reads Git history.
