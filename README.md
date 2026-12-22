# Hello Extension

A tiny first Chrome extension: click its toolbar button to open a popup that says "Hello World!" It uses Manifest V3 and plain HTML, so there are no packages to install or build commands to run.

This repo is a simple starting point for following along with the demo and trying a first extension of your own.

## What you need

- Google Chrome on a desktop computer
- This repository downloaded to your computer
- A text editor, if you want to change the extension

## Get the files

Either clone the repository:

```bash
git clone https://github.com/asterdoescomputing/hello-extension.git
```

Or use GitHub's **Code > Download ZIP** option and unzip the download. Keep track of the folder where you save the files; you'll select that folder in Chrome.

<p align="center">
  <img src="preview.jpg" width="100" hspace="10" />
  <img src="illustration.jpg" width="100" hspace="10" />
</p>

## Load the extension in Chrome

1. Open `chrome://extensions` in Chrome.
2. Turn on **Developer mode** using the switch near the top-right.
3. Select **Load unpacked**.
4. Choose the `hello-extension` folder - the one that contains `manifest.json`.
5. Open a new tab. If the extension's icon is not visible in the toolbar, select the puzzle-piece **Extensions** button and pin **Hello Extension**.
6. Select the extension's icon. The popup should display **Hello World!**

There's no separate install or build step. Chrome reads the extension directly from this folder.

## How it works

The project has just two files:

- `manifest.json` tells Chrome this is a Manifest V3 extension, gives it a name and version, and points its toolbar button to `popup.html`.
- `popup.html` contains the text and a small amount of CSS shown when you click the button.

There's no JavaScript, backend, or special permission in this example. The popup is a regular HTML page.

## Make a change

1. Edit `popup.html` in your text editor. Try changing the heading or adding a sentence.
2. Save the file.
3. Go back to `chrome://extensions` and select the reload icon on the **Hello Extension** card.
4. Click the extension's toolbar icon again to see your change.

If you change `manifest.json`, make sure it remains valid JSON (for example, property names and text values need double quotes, and the final property must not have a trailing comma), then reload the extension.

## If something goes wrong

- **Chrome can't load the extension:** Check that you selected the folder containing `manifest.json`, not a parent folder or the HTML file itself.
- **The popup still shows the old version:** Save your changes, reload the extension on `chrome://extensions`, then close and reopen the popup.
- **Chrome reports a manifest error:** Check `manifest.json` for missing quotes, commas, or braces.

## Keep exploring

Once this works, try changing the popup's layout and styles. To build features beyond a static popup, you can learn about extension scripts, permissions, and Chrome's extension APIs in the [Chrome Extensions documentation](https://developer.chrome.com/docs/extensions/).
