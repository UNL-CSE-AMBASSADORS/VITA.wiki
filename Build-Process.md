We utilize [npm](https://www.npmjs.com/) to handle our build processes for both local development and production. This document details the commands to use for both and what functions they perform. The `./package.json` file contains all the build scripts, and any of them can be run individually by executing the command `npm run SCRIPT_NAME` from the root directory of the project. The NPM build process takes care of building CSS and JS files and other functions, and places the new files in the `./dist/` directory.

## Local Development
Local development uses a lighter build process that is optimized for developing and debugging. The `dev` build process just transpiles JS and pre-processes CSS. There are multiple ways to run the `dev` build process. 
* Option 1
  * This is what you will typically use while developing. 
  * This option watches files for changes and automatically rebuilds them so you don't need to execute a command every time you make a change to a JS/CSS file
  * Run `npm run watch`
* Option 2
  * This is what you will use if you just need to one-off build
  * Run `./scripts/build.sh`


## Production
The `prod` build process is used when deploying to the production server. In addition to transpiling JS and pre-processing CSS, it minifies JS/CSS, obfuscates JS, and creates a hashed version of every JS/CSS file and updates references to those files to the hashed version (this is "cache-busting"). 
* The `prod` build is started by running `./scripts/build.sh prod`

Note that this build process literally changes file contents--do not commit/push those changes to dev/master!


## Explanation of Functions
The process includes:
* Transpiling JS
  * This way, we can use ES6+ features without breaking compatibility with older browsers thus maximizing the number of systems this software will work on
* Pre-processing CSS
  * This includes transpiling newer features to lower versions, adding in necessary browser-specific style, and minifying CSS
* Minifying JS
  * This makes it so that there is less bytes to send to the front-end, thus improving site load speeds
* Obfuscating JS
  * This makes the code harder to read so that it is harder to copy or reverse engineer
* Cache-busting
  * This is a way of ensuring the browser receives the newest version of the JS/CSS code any time a change is made (that is, the browser isn't using a cached version of the code that is out-of-date)