- [Yarn](https://github.com/yarnpkg/yarn) is used For managing dependencies
- [@grrr/gulpfile](https://github.com/grrr-amsterdam/gulpfile) is used for generating/processing assets
- The `gulp.json` file inside the theme folder is used to configure `@grrr/gulpfile`

## Commands

Commands should be run from inside the theme folder*: `web/app/themes/<theme-name>`

\* It's possible to add a symlink in the root of the project to the `package.json` and `node_modules` folder. This will allow you to run the build commands from the root.

#### Build assets

```
$ yarn build
```

#### Build assets & watch for changes

```
$ yarn watch
```

This will watch for changes in assets, and launch a proxy server on port `3000` (eg. `http://localhost.example.com:3000`)

#### Build minified/revisioned assets

```
$ yarn build:production
```

Note that this is done automatically when using the included deployment strategy.

---

```sh
# Build assets.

$ yarn build

# Build assets & watch for changes.
# This will watch for changes in assets, and launch a proxy server on 
# port `3000` (eg. `http://localhost.example.com:3000`).

$ yarn watch

# Build minified/revisioned assets.
# Note that this is done automatically when using the included deployment strategy.

$ yarn build:production

```
