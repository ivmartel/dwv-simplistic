# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the project follows [Semantic Versioning](https://semver.org/).

## [v0.11.0](https://github.com/ivmartel/dwv-simplistic/releases/tag/v0.11.0) - 2026-11-30

### Breaking changes

- The custom element is renamed from `<dwv-simple>` to `<dwv-viewer>`
  ([#539](https://github.com/ivmartel/dwv-simplistic/issues/539)), and its
  class export from `DwvComponent` to `DwvViewer`.
- The `urls` attribute is now white space separated instead of comma
  separated ([#389](https://github.com/ivmartel/dwv-simplistic/issues/389)).
- The inner structure is now `header`, `content` (with `layerGroup` and
  the `right-panel`) and `footer` instead of `toolbar`, `layerGroup` and
  `legend` ([#356](https://github.com/ivmartel/dwv-simplistic/issues/356)).
  Update any `::part()` CSS selectors.
- Element ids inside the component are prefixed with the viewer id
  (`<viewerId>-<name>`). The viewer id is the element `id` attribute if
  set, else a random id.
- `dist/` is no longer committed to the repository: it is built when the
  npm package is created.

### Added

- `tools` attribute to choose the viewer tools: `Scroll`, `ZoomAndPan`,
  `WindowLevel` and `Draw`
  ([#88](https://github.com/ivmartel/dwv-simplistic/issues/88)).
- `theme` attribute with `light`, `dark`, `blue` and `pink` themes; when
  two are given, they follow the `prefers-color-scheme` setting
  ([#373](https://github.com/ivmartel/dwv-simplistic/issues/373)).
- Draw shapes and a shape selector: Arrow, Rectangle, Circle, Ellipse,
  Protractor and Roi next to the Ruler
  ([#353](https://github.com/ivmartel/dwv-simplistic/issues/353)).
- Right panel with the annotation list: go to, select, show or hide,
  change colour, delete and view the quantification of annotations; lock,
  hide labels and save annotation groups as DICOM SR.
- DICOM information overlay on the image
  ([#228](https://github.com/ivmartel/dwv-simplistic/issues/228)).
- Search field in the DICOM tags dialog.
- The `uri` and `urls` attributes are watched: changing them loads the
  new data.
- The viewer is released when the element is removed from the document.
- Several viewers can be used on the same page.

### Changed

- Updated dwv from 0.35.1 to 0.37.0.
- Load errors and aborts are shown in a transient message instead of an
  alert (errors) or a console warning (aborts).
- The component uses the full available height.

### Fixed

- The DICOM tags slider supports multi volume data (merge ids).
- Manual window level preset handling.
- Undo of annotation changes.
- Keyboard events are listened to on the viewer instead of the window,
  and the image can take the focus.

---

## [v0.10.0](https://github.com/ivmartel/dwv-simplistic/releases/tag/v0.10.0) - 07/07/2025

### Changed

- Update dwv to v0.35.0
- Switch to module type project [#274](https://github.com/ivmartel/dwv-simplistic/issues/274)
