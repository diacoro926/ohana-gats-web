# Ohana Gats Web

Website built with [Hugo](https://gohugo.io/) using the [Beautiful Hugo](https://github.com/halogenica/beautifulhugo) theme.

## Getting Started

### Prerequisites

- [Git](https://git-scm.com/)
- [Hugo](https://gohugo.io/installation/)

### Clone the Repository

Clone the repository together with all its submodules:

```bash
git clone --recurse-submodules https://github.com/diacoro926/ohana-gats-web.git
```

This automatically downloads the Beautiful Hugo theme into:

```text
themes/beautifulhugo
```

If you have already cloned the repository without its submodules, initialize them with:

```bash
git submodule update --init --recursive
```

### Run Locally

Enter the project directory:

```bash
cd ohana-gats-web
```

Start the Hugo development server:

```bash
hugo server
```

Open the local website at:

```text
http://localhost:1313/
```

## Build

To generate the production website:

```bash
hugo --minify
```

The generated files will be available in the `public/` directory.

## Deployment

The website is deployed to GitHub Pages using GitHub Actions.

The deployment workflow can be started manually from the **Actions** tab in the GitHub repository.

## Theme

This project uses [Beautiful Hugo](https://github.com/halogenica/beautifulhugo) as a Git submodule.

To update the submodule:

```bash
git submodule update --remote --recursive
```

---

**Repository:** https://github.com/diacoro926/ohana-gats-web
