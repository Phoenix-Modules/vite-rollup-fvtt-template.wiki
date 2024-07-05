# Getting started using the vite-rollup fvtt templage

## Steps to get started

* Clone the repository
* Go into the folder and remove the .git folder (So you can create your own git repository for your project)
* Go into src/module.json and change your settings there,  leave everything wrapped in {{handlebars}} alone unless you do not intend to use github actions
* Go into package.json and update your package name and description, remove my common library from dependencies if you do not wish to use it. 
  * Details on common library here: https://github.com/Phoenix-Modules/common-library
* Open up a console, either via your IDE, the command prompt, or your favorite console emulator (I Use Rider)
* Navigate to the root project folder, and run either npm install or yarn install (whichever you prefer)
* Open up the folder in your preferred IDE and and start coding, starting with the module.js file in src/ folder

## When ready to build

* All built files are placed in the dist/ folder
* In the console/command prompt/emulator, type "npm run build" or "yarn build", this should bundle all of your code and place it in the dist/ folder.
  * There is also "npm run dev-build" or "yarn dev-build" to build for development, this is not needed if you don't have any packs in your module
  * "npm run watch" and "yarn watch" are also available, this will auto build files as you change them, press CTRL+C to exit watch
  * I have not gone through the process of setting this up to work with foundry's hot-reload, I'm welcome to a PR that modifies the vite configs to do so
* If you have your folder linked, you can refresh your local foundry and see your changes.

