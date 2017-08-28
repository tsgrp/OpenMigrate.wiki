## Prerequisites

* node > 6.9.0
* npm > 3
* @angular/cli > 1.0

## Tips on handling different versions of Node/Npm

We recommend using [Nodist](https://github.com/marcelklehr/nodist). It is a natural NodeJS and Npm version manager for windows. It is highly recommended to uninstall all existing NodeJS & Npm before installing Nodist.

## How to install AngularCLI

After you have node > 6.9.0 and npm > 3, please run `npm install -g @angular/cli` in console.
Above command does not just install angular itself, it also install all other Angular related and must-have dependencies such as Webpack and angular compiler.

## Getting Started

After checking out the code, remember to first run `npm install` to install all the front end dependencies before any processes.

## Code scaffolding (AngularCLI blueprint)

For example, run `ng generate component component-name` to generate a new component.
You can also use `ng generate directive|pipe|service|class|module NAMEYOUWANT`.

**Tips**:

You can append `--dry-run` at the end for each command, the console would print out files that will be created by your comment. After you make sure it looks good, you can remove the --dry-run and rerun it. It is the best way to test out your blueprint before apply it.

## Development server

Run `npm run start` for a dev server. Electron application window will be opened automatically. The app will also automatically reload if you change any of the source files.

## Application Build

Run `npm run build` to build the project. The build artifacts will be stored in the `dist/` directory. It is built via a custom webpack file/process which merges Electron and AngularCLI together.

## Application Packaging

Run `npm run package:target` (win/mac/linux) to build binary releases for the specified plattform(s) as an Electron application.
P.S. Please make sure to run `npm run build` before packaging.

## Running unit tests

Run `npm run test` to execute the unit tests via [Karma](https://karma-runner.github.io).

## Running end-to-end tests

Run `npm run e2e` to execute the end-to-end tests via [Protractor](http://www.protractortest.org/).

## Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI README](https://github.com/angular/angular-cli/blob/master/README.md).
