# Developer documentation

**If you are looking for:**
  * Documentation about how to use the front-end-tracker, take a look at the [README.md](https://github.com/zaproxy/front-end-tracker).

## Build the app

```bash
npm install
npm run build
```
  * [Browserify](https://github.com/browserify/browserify) takes care of generating the bundle to be injected into webpages.
  * [uglify-es](https://www.npmjs.com/package/uglify-es) takes care of minifying the bundle to be injected into webpages.

Then `dist/front-end-tracker.js` contains the application to be imported into the webpages you want to track.


## Dev

```bash
npm install
npm run watch
```

[Watchify](https://github.com/browserify/watchify) takes care of the rebuild on file changes and generates the `bundle.js` to be injected into webpages.

## API documentation

We annotated our code to be able to generate API documentation using [jsdoc](https://github.com/jsdoc3/jsdoc).

```bash
npm install
npm run doc
```
This will generate the browsable content in the `docs/` folder.