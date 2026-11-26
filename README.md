# PortfolioTerminal

Personal portfolio of Pierfrancesco Amendola, styled like a Neovim terminal: animated code-wall intro, keyboard navigation (`j`/`k`, `enter`, `:theme`) and 8 color themes.

Live: https://pierfrancescoamendola.github.io/PortfolioTerminal/

Built from [pavanjoshi914/dev-portfolio-template](https://github.com/pavanjoshi914/dev-portfolio-template) (MIT).

## Edit

All data lives in `portfolio.config.json`. After editing:

```sh
node scripts/build-data.mjs --fetch-github
python3 serve.py   # http://localhost:8767/
```

No build step: the site is plain HTML, CSS and ES modules.
