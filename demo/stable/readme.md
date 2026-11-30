# dwv-simplistic

Medical (DICOM) image viewer web component using [DWV](https://github.com/ivmartel/dwv)
(DICOM Web Viewer). This repository mainly provides the `<dwv-viewer>` web
component, bundled as an ES module, and comes with a demo site that uses it.

Simple usage: in an HTML document, import the library and add `<dwv-viewer urls="..."></dwv-viewer>` to
its body. This will display the image and a toolbar with basic tools (scroll, zoom, window level...). See it live in the [demo page](https://ivmartel.github.io/dwv-simplistic/).

All coding/implementation contributions and comments are welcome. Releases should be ready for deployment.

dwv-simplistic is not certified for diagnostic use. Released under GNU GPL-3.0 license (see [license.txt](license.txt)).

[![Node.js CI](https://github.com/ivmartel/dwv-simplistic/actions/workflows/nodejs-ci.yml/badge.svg)](https://github.com/ivmartel/dwv-simplistic/actions/workflows/nodejs-ci.yml)

## Available Scripts

 - `install`: install dependencies
 - `start`: serve at localhost:8080 with live reload
 - `lint`: lint js code
 - `test`: run the unit tests
 - `test-ci`: run the unit tests with a coverage report (in `build/coverage/`)
 - `build`: build the library bundle (in `dist/`)
 - `build-demo`: build the demo site (in `build/demo/`)

## Steps to run the viewer from scratch

```sh
# get the code
git clone https://github.com/ivmartel/dwv-simplistic.git

# move to its folder
cd dwv-simplistic

# install dependencies
yarn install

# call the start script to launch the viewer on a local server
yarn run start
```

You can now open a browser at http://localhost:8080 and enjoy!

## DWVs' Web workers
The build places the web workers used in dwv (`*.worker.min.js`) next to the
main bundle in `dist/`. They are loaded relative to the bundle URL, so serve
them from the same folder as `dwvsimplistic.min.js`.
