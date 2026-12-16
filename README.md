# Creating Access Static Archive

This is a static version of the WP site created for Creating Access to HBCU Library Alliance Archives.

## About

This project uses [11ty](https://www.11ty.dev/) to generate the site and does a clean content port of the [WordPress site](https://web.archive.org/web/20240527193015/https://creating-access.hbculibraries.org/).

## Local Development

* [Node.js 26](https://nodejs.org/) and [pnpm 12](https://pnpm.io/)
* [vscode](https://code.visualstudio.com/)
* [git](https://www.git-scm.com/)

* Clone the repo (`git clone git@github.com:clirdlf/creating-access.hbculibraries.org.git`)
* Open the project in VSCode (`cd creating-access.hbculibraries.org && code .`)
* Install the dependencies (`pnpm install --frozen-lockfile`)
* Start the dev server (`pnpm start`)
* View the awesomeness <http://localhost:8080>

Once you have made your changes, push to github and GitHub actions will build the site for production.
