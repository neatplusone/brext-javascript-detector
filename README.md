# JavaScript Detector

A tiny Firefox extension that lists the JavaScript files a page loads. Click its
toolbar button to see the URL of every `.js` file fetched since the last page
load, and **Copy All JS URLs** to put the list on the clipboard, one URL per line.

Useful for a quick look at what a site pulls in, or as input for other tools (for
sourcemaps, see [brext-sourcemap-detector](https://github.com/neatplusone/brext-sourcemap-detector)).

## Install

It isn't on an add-on store. In Firefox, open `about:debugging#/runtime/this-firefox`,
choose **Load Temporary Add-on…** and pick `manifest.json` from this folder. Firefox
removes temporary add-ons when it restarts.

## How it works

- `background.js` watches completed requests (`webRequest.onCompleted`) and keeps
  each URL that ends in `.js` (a query string is allowed).
- The list is cleared whenever a page finishes loading (`webNavigation.onCompleted`).
- `popup.js` asks the background script for the list and shows it.

## Limits

- Firefox only: it uses the `browser.*` API and Manifest V2.
- The list is shared by all tabs, and a page load in any tab or frame clears it.
- Scripts are matched by URL, so a script served without a `.js` extension, or
  inline in the page, isn't listed.
