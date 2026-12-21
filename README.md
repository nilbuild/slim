<p align="center">
  <img align="center" width="96" height="96" src="./.github/brand.svg">
  <h2 align="center">Slim</h2>

  <p align="center">Local HTTPS domains, share links and a network debugger for macOS and Linux.</p>

  <p align="center">
    <a href="https://slim.sh"><img src="https://img.shields.io/badge/Visit-slim.sh-black.svg"/></a>
    <a href="https://github.com/nilbuild/slim/releases/latest"><img src="https://img.shields.io/github/v/release/nilbuild/slim?label=release&color=black"/></a>
  </p>
</p>

### What is it?

- Local domains like `myapp.test` with trusted HTTPS, instead of `localhost:3000`
- Share links: put localhost on a public `slim.show` URL or your own domain
- Publish a folder as a site, with passwords, comments and custom domains
- Network debugger: see, filter and rewrite every request your apps make
- A `slim` command line tool for all of it
- Apps for macOS and Linux that update themselves

### Download

Get the app from [slim.sh](https://slim.sh/#download) or the [latest release](https://github.com/nilbuild/slim/releases/latest): a universal `.dmg` for Apple Silicon and Intel Macs, or a `.deb` or `.rpm` for Linux (x86_64 and arm64). The app includes the `slim` command. Just the command line tool, on macOS or Linux:

```sh
curl -fsSL https://slim.sh/install.sh | sh
```

### Changelog

Every release and what changed is on the [releases page](https://github.com/nilbuild/slim/releases). The app shows the same notes under **What's new**.

### Feedback and issues

Found a bug or have an idea? [Open an issue](https://github.com/nilbuild/slim/issues/new/choose).

---

This repository holds Slim's releases and issue tracker; the source lives elsewhere. The original Go CLI is on the [`go-cli`](https://github.com/nilbuild/slim/tree/go-cli) branch.
