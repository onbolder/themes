# Bolder themes

Starter themes for [Bolder](https://onbolder.com) hosted storefronts. All of them use the v2 theme structure.

| Theme | Description |
|-------|-------------|
| [`blank`](themes/blank) | A minimal theme that renders every page, meant to be built on. |
| [`kickstart`](themes/kickstart) | A complete online shop with home sections, ready to restyle. |

## Start a project

With [`bolder-cli`](https://www.npmjs.com/package/bolder-cli) 0.0.7 or later:

```bash
npm install -g bolder-cli
bolder login
bolder new my-theme --from https://github.com/onbolder/themes --path themes/blank
```

Use `--path themes/kickstart` to start from a complete shop instead.

Later, bring in the theme's updates without losing your changes:

```bash
bolder merge
```

## Documentation

- [Building themes](https://developers.onbolder.com/frontend/themes): Liquid objects, filters and tags
- [Theme structure](https://developers.onbolder.com/frontend/themes/structure)
- [Bolder CLI](https://developers.onbolder.com/cli) and the [theme workflow](https://developers.onbolder.com/cli/guides)

## Contributing

This repository is generated from Bolder's internal themes repository, so changes made here are overwritten. Please open an issue instead of a pull request.

## License

[MIT](LICENSE)
