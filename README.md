# clabel-js
Support for a Brother P-Touch 1230PC label printer (and potentially
other - untested - Brother P-Touch printers), with a simple browser-based
UI that lets you design complex labels using HTML).

# Example
![UI](browser/images/cover.png)

# Usage
There are two parts to the application, a simple server which is run
on the machine where the printer is physically connected, and a UI that
runs in a browser.

The server requires an installation of [node.js](https://nodejs.org). Clone this repository into a new directory and change to it. Then run `npm install` in the `browser` and `server` subdirectories. Then in the `server` subdirectory, run:
```
node server/bin/server.js
```
(Run it with -h for help)

Load the UI in a browser using `<server host>:9094` e.g. `localhost:9094`. You can change the port using options when you start the server.

Labels can be saved and reloaded. They are written to $HOME/Labels as individual JSON files.
