#Requirements

All the following instructions are available for Ubuntu 16.04.

## Clone this repository 

`git clone https://github.com/DDorch/jacase.git`

## NodeJS installation

For installing nodeJS on Ubuntu see: https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04

## NodeJS Packages installation

Open a terminal in the source directory of the repository and type:

`npm install`

If `npm ERR! Please try running this command again as root/Administrator.` error occures, type `sudo npm install`. If node is installed from nvm, use the complete path to npm because it will not be in the administrator's path.

## Start the transpilation and http service service

In the source directory, type: `npm start`

In case of error `Error: angular2-quickstart@1.0.0 start: `concurrent "npm run tsc:w" "npm run lite"` refer to this ressource: http://stackoverflow.com/questions/34335340/angular2-quickstart-npm-start-is-not-working-correctly#34367208
