# Enrique Díaz Ocampo — Academic Website

Starter source for a Quarto academic website hosted at:

`https://enriquediazo.github.io`

See [Maintaining publications and talks](_publications.md) for entry formats, sources and open questions.

## 1. Repository name

The GitHub repository must be named exactly:

`EnriqueDiazO.github.io`

because the GitHub username is `EnriqueDiazO`.

## 2. Install Quarto

Check whether it is already installed:

```bash
quarto --version
```

Use the official Quarto Linux installer when necessary, then verify:

```bash
quarto check
```

## 3. Preview locally

From the repository directory:

```bash
quarto preview
```

Stop the preview with `Ctrl+C`.

## 4. Render the site

```bash
quarto render
```

The rendered website is written to `docs/`.

## 5. Commit and push

```bash
git add .
git commit -m "feat: create academic homepage"
git push origin main
```

## 6. Configure GitHub Pages

In the repository:

1. Open **Settings**.
2. Open **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main**.
5. Select folder **/docs**.
6. Save.

## 7. Update the site

After editing any `.qmd` file:

```bash
quarto render
git add .
git commit -m "content: update academic website"
git push origin main
```
