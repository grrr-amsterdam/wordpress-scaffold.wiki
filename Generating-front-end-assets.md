The [@grrr/gulpfile](https://github.com/grrr-amsterdam/gulpfile) package is used for generating/processing assets, and [Yarn](https://github.com/yarnpkg/yarn) is used for managing the dependencies.

Commands should be run from inside the theme folder*: 

```sh
web/app/themes/<theme-name>/
```

### Build assets

```sh
# Build once
$ yarn build

# Build & watch for changes
$ yarn watch
```

The latter will watch for changes in assets, and launch a proxy server on port `3000` (eg. `http://localhost.example.com:3000`)

### Build minified/revisioned assets

```sh
$ yarn build:production
```

Note that this is done automatically when using the included deployment strategy.

### Folders

By default, the front-end assets are located in the following folders:

```sh
# The assets
web/app/themes/<theme-name>/assets/*

# The generated assets
web/app/themes/<theme-name>/assets/build/
```

### Configuration

The `gulp.json` file inside the theme folder is used to configure `@grrr/gulpfile`. Please refer to [@grrr/gulpfile](https://github.com/grrr-amsterdam/gulpfile) for more detailed instructions.

\* It's possible to add a symlink in the root of the project to the `package.json` and `node_modules` folder. This will allow you to run the build commands from the root.