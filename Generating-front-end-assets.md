The [@grrr/gulpfile](https://github.com/grrr-amsterdam/gulpfile) package is used for generating/processing assets, and [Yarn](https://github.com/yarnpkg/yarn) is used for managing dependencies.

### Building assets

Commands are normally run from inside the theme folder (`web/app/themes/<theme-name>/`). However, there are two symlinks in the root of the project which should enable you to run these commands from the root as well:

```sh
# Build once
$ yarn build

# Build & watch for changes
$ yarn watch
```

The latter will watch for changes in assets, and launch a proxy server on port `3000` (eg. `http://localhost.example.com:3000`)

### Configuring @grrr/gulpfile

The `gulp.json` file inside the theme folder is used to configure `@grrr/gulpfile`. \
Please refer to [@grrr/gulpfile](https://github.com/grrr-amsterdam/gulpfile) for more detailed instructions.


### Folders

By default, the front-end assets are located in the following folders:

```sh
# The assets
web/app/themes/<theme-name>/assets/*

# The generated assets
web/app/themes/<theme-name>/assets/build/
```

---

See also:

- [Prerequisites](Prerequisites) with instructions to install Node.js and Yarn