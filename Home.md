# Welcome to the RDMT_Collection wiki!

## setup

`npm create vite@latest`
`npm install jspreadsheet-ce@5`

## vite config

* add base public path to _vite.config.ts_ file

`export default defineConfig({
  base: "/REPONAME/",
  plugins: [],
  resolve: {
    alias: [   
    ]
  },
}
`
* push up your _/dist_ folder into a new or existing _gh-pages branch_

`npm run build`
`git subtree push --prefix dist origin gh-pages`

## GitHub Pages

* (Repo's) settings -> Pages
* under _Build and Deployment_, for source -> pick _Deploy from a branch_
* for your branch, pick _gh-pages_
* save

## install the _gh-pages_ _node_ module

* `npm install gh-pages --save-dev`

* add scripts param to _package.json_ file

`
"scripts": {
  ...
  "predeploy": "npm run build",
  "deploy": "gh-pages -d dist",
  ...
}
`
## deploy

* npm run deploy


!! many thanks to Monica K. https://mkay11.medium.com/how-to-deploy-your-vite-vue-3-application-in-github-pages-2023-2b842f50576aV (Jul 7, 2023) and to https://bossanova.uk/jspreadsheet/docs/getting-started