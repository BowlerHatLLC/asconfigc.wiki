## Build Status

[![Build Status](https://travis-ci.org/BowlerHatLLC/asconfigc.svg?branch=master)](https://travis-ci.org/BowlerHatLLC/asconfigc)

## FAQ

### What is an `asconfig.json` file?

In the [ActionScript and MXML extension for Visual Studio Code](https://nextgenactionscript.com/vscode/), an [`asconfig.json`](https://github.com/BowlerHatLLC/vscode-nextgenas/wiki/asconfig.json) file is used to store settings for a single project. It contains compiler options, AIR application settings, and more.

The [`asconfigc`](https://www.npmjs.com/package/asconfigc) utility may also read the same [`asconfig.json`](https://github.com/BowlerHatLLC/vscode-nextgenas/wiki/asconfig.json) file to compile the project from the command line.

### When I install `asconfigc`, why do I get an older version instead of the newest version?

If you run `asconfigc -v` and the version number does not match the newest version listed on the [Node Package Manager website](https://www.npmjs.com/package/asconfigc), you may have an out-of-date version of Node.js installed on your computer. When new versions of the `asconfigc` utility are released, the minimum version of Node.js required by `asconfigc` will typically be set to the major version of that is considered LTS (Long Term Support) at that time.

After you update Node.js, try installing `asconfigc` again.