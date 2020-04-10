## Introduction
Every project has its beginning in setting up some basic structure and tooling. You will build a calculator for Math-magicians Inc using `create-react-app`, a tool built by developers at Facebook to help you build React applications, saving you from time-consuming setup and configuration.

## Requirements

1. Use `create-react-app` to initialize a new React app
    - Documentation: [https://github.com/facebook/create-react-app](https://github.com/facebook/create-react-app)
```sh
$ npx create-react-app@3.x react-calculator
npx: installed 99 in 14.968s

Creating a new React app in /mnt/d/Google_Drive/Microverse/6.React/react-calculator.

Installing packages. This might take a couple of minutes.
Installing react, react-dom, and react-scripts with cra-template...

yarn add v1.21.1
[1/4] Resolving packages...
[2/4] Fetching packages...
.
.
.

Done in 12.43s.

Success! Created react-calculator at ../react-calculator
Inside that directory, you can run several commands:

  yarn start
    Starts the development server.

  yarn build
    Bundles the app into static files for production.

  yarn test
    Starts the test runner.

  yarn eject
    Removes this tool and copies build dependencies, configuration files
    and scripts into the app directory. If you do this, you can’t go back!

We suggest that you begin by typing:

  cd react-calculator
  yarn start

Happy hacking!
```

2. Delete any unnecessary file or asset
```
react-calculator
├── README.md
├── node_modules
├── package.json
├── .gitignore
├── public
│   ├── favicon.ico
│   ├── index.html
│   └── manifest.json
└── src
    ├── index.js
    ├── index.css
    ├── 
    ├── 
    ├── 
    ├── 
    └── 
```

2.1 Install prop-types

```
$ npm install --save prop-types

+ prop-types@15.7.2
removed 7 packages, updated 1 package and audited 1279334 packages in 20.013s

60 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```
Source [here](https://www.npmjs.com/package/prop-types) & [here](https://reactjs.org/docs/typechecking-with-proptypes.html).

2.2 Install big.js

```
$ npm install big.js

+ big.js@5.2.2
removed 7 packages, updated 1 package and audited 1279335 packages in 12.308s

60 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

Source [here](https://www.npmjs.com/package/big-js)


3. Run the application with `npm start` and make sure that everything works correctly.
```
Starting the development server...
> react-calculator@0.1.0 start /mnt/d/Google_Drive/Microverse/6.React/react-calculator
> react-scripts start

Compiled with warnings.

./src/index.js
  Line 1:8:  'React' is defined but never used     no-unused-vars
  Line 2:8:  'ReactDOM' is defined but never used  no-unused-vars

Search for the keywords to learn more about each warning.
To ignore, add // eslint-disable-next-line to the line before.
```

4. Follow the instructions in `create-react-app-buildpack` to deploy the app to Heroku

#### Initialize a git repo
```
$ git init
Initialized empty Git repository in ../react-calculator/.git/

$ git add .

$ git commit -m 'first commit'
[master (root-commit) 4ccf27a] first commit
 14 files changed, 11128 insertions(+)
 create mode 100644 .eslintrc.json
 create mode 100644 .gitignore
 create mode 100644 .stickler.yml
 create mode 100644 package.json
 create mode 100644 public/favicon.ico
 create mode 100644 public/index.html
 create mode 100644 public/logo192.png
 create mode 100644 public/logo512.png
 create mode 100644 public/manifest.json
 create mode 100644 public/robots.txt
 create mode 100644 readme.md
 create mode 100644 src/index.css
 create mode 100644 src/index.js
 create mode 100644 yarn.lock

$ git remote add origin https://github.com/geraldgsh/react-calculator.git

$ git push -u origin master
Enumerating objects: 18, done.
Counting objects: 100% (18/18), done.
Delta compression using up to 8 threads
Compressing objects: 100% (17/17), done.
Writing objects: 100% (18/18), 197.09 KiB | 8.57 MiB/s, done.
Total 18 (delta 0), reused 0 (delta 0)
To https://github.com/geraldgsh/react-calculator.git
 * [new branch]      master -> master
Branch 'master' set up to track remote branch 'master' from 'origin'.

```
#### Create a Heroku app

```
$ heroku login
 »   Warning: heroku update available from 7.35.0 to 7.35.1.
heroku: Press any key to open up the browser to login or q to exit:
Opening browser to https://cli-auth.heroku.com/auth/cli/browser/b4970bcb-a731-4fc1-a437-2d64a67f438a
heroku: Waiting for login...
Logging in... done
Logged in as xxxxh@xxxmail.com

$ heroku apps:destroy
 »   Warning: heroku update available from 7.35.0 to 7.39.2.
 !    WARNING: This will delete react-calculate including all add-ons.
 !    To proceed, type react-calculate or re-run this command with --confirm
 !    myapp

> myapp
Destroying myapp (including all add-ons)... done

$ heroku create
 »   Warning: heroku update available from 7.35.0 to 7.39.2.
Creating app... done, protected-coast-99868
https://protected-coast-99868.herokuapp.com/ | https://git.heroku.com/protected-coast-99868.git

$ heroku apps:destroy
 »   Warning: heroku update available from 7.35.0 to 7.39.2.
 !    WARNING: This will delete react-calculate including all add-ons.
 !    To proceed, type react-calculate or re-run this command with --confirm
 !    myapp

> myapp
Destroying react-calculate (including all add-ons)... done

$ sudo apt-get update && sudo apt-get upgrade heroku
[sudo] password for xxxx:
Hit:1 http://archive.ubuntu.com/ubuntu xenial InRelease
Get:2 http://security.ubuntu.com/ubuntu xenial-security InRelease [109 kB]
Get:3 https://cli-assets.heroku.com/apt ./ InRelease [2,879 B]
Hit:4 https://deb.nodesource.com/node_8.x xenial InRelease
Get:5 http://archive.ubuntu.com/ubuntu xenial-updates InRelease [109 kB]
Get:6 https://dl.yarnpkg.com/debian stable InRelease [17.1 kB]
.
.
.

$ heroku apps:rename react-calculate --app protected-coast-99868
 »   Warning: heroku update available from 7.35.0 to 7.39.2.
Renaming protected-coast-99868 to react-calculate... done
https://react-calculate.herokuapp.com/ | https://git.heroku.com/react-calculate.git
Git remote heroku updated
 !    Don't forget to update git remotes for all other local checkouts of the
 !    app.

$ heroku create react-calculate --buildpack mars/create-react-app
 »   Warning: heroku update available from 7.35.0 to 7.39.2.
Creating react-calculate... done
Setting buildpack to mars/create-react-app... done
https://react-calculate.herokuapp.com/ | https://git.heroku.com/react-calculate.git

```

#### Commit and deploy to Heroku
```
$ git push heroku milestone-one:master
Enumerating objects: 29, done.
Counting objects: 100% (29/29), done.
Delta compression using up to 8 threads
Compressing objects: 100% (28/28), done.
Writing objects: 100% (29/29), 198.19 KiB | 7.62 MiB/s, done.
Total 29 (delta 6), reused 0 (delta 0)
remote: Compressing source files... done.
remote: Building source:
remote:
remote: -----> React.js (create-react-app) multi app detected
remote: =====> Downloading Buildpack: https://github.com/heroku/heroku-buildpack-multi.git
remote: =====> Detected Framework: Multipack
remote: =====> Downloading Buildpack: https://github.com/heroku/heroku-buildpack-nodejs.git
remote: =====> Detected Framework: Node.js
.
.
remote:        Released v3
remote:        https://react-calculate.herokuapp.com/ deployed to Heroku
remote:
remote: Verifying deploy... done.
To https://git.heroku.com/react-calculate.git
 * [new branch]      milestone-one -> master
```

### Add a remote for your Production app and deployu
By convention, the remote name "heroku" is typically used for the production application.
```
$ git remote add heroku https://git.heroku.com/app.git
$ git push heroku master
```

### List your git remotes
```
$ git remote -v
```

#### Make sure the Heroku app works correctly
```
$ heroku open
 »   Warning: heroku update available from 7.35.0 to 7.39.2.
```

#### Push everything to Github
```
$ git push -u origin milestone-one
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 8 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 277 bytes | 277.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/geraldgsh/react-calculator.git
   e078c7c..86f292d  milestone-one -> milestone-one
Branch 'milestone-one' set up to track remote branch 'milestone-one' from 'origin'.
```

#### Documentation: [https://github.com/mars/create-react-app-buildpack](https://github.com/mars/create-react-app-buildpack)

### Setup ESLint

```
$ npm install eslint eslint-config-airbnb --save-dev

> core-js@2.6.11 postinstall /mnt/d/Google_Drive/Microverse/6.React/react-calculator/node_modules/babel-runtime/node_mod
ules/core-js
> node -e "try{require('./postinstall')}catch(e){}"

Thank you for using core-js ( https://github.com/zloirock/core-js ) for polyfilling JavaScript standard library!

The project needs your help! Please consider supporting of core-js on Open Collective or Patreon:
> https://opencollective.com/core-js
> https://www.patreon.com/zloirock

Also, the author of core-js ( https://github.com/zloirock ) is looking for a good job -)
.
.
```

```
$ npx eslint --init
? How would you like to use ESLint? To check syntax, find problems, and enforce code style
? What type of modules does your project use? JavaScript modules (import/export)
? Which framework does your project use? React
? Does your project use TypeScript? No
? Where does your code run? Browser
? How would you like to define a style for your project? Use a popular style guide
? Which style guide do you want to follow? Airbnb: https://github.com/airbnb/javascript
? What format do you want your config file to be in? JSON
Checking peerDependencies of eslint-config-airbnb@latest
The config that you've selected requires the following dependencies:

eslint-plugin-react@^7.19.0 eslint-config-airbnb@latest eslint@^5.16.0 || ^6.8.0 eslint-plugin-import@^2.20.1 eslint-plu
gin-jsx-a11y@^6.2.3 eslint-plugin-react-hooks@^2.5.0 || ^1.7.0
? Would you like to install them now with npm? Yes
Installing eslint-plugin-react@^7.19.0, eslint-config-airbnb@latest, eslint@^5.16.0 || ^6.8.0, eslint-plugin-import@^2.2
0.1, eslint-plugin-jsx-a11y@^6.2.3, eslint-plugin-react-hooks@^2.5.0 || ^1.7.0
npm WARN rollback Rolling back readable-stream@2.3.7 failed (this is probably harmless): EINVAL: invalid argument, lstat
 '/mnt/d/Google_Drive/Microverse/6.React/react-calculator/node_modules/fsevents/node_modules'
npm WARN tsutils@3.17.1 requires a peer of typescript@>=2.8.0 || >= 3.2.0-dev || >= 3.3.0-dev || >= 3.4.0-dev || >= 3.5.
0-dev || >= 3.6.0-dev || >= 3.6.0-beta || >= 3.7.0-dev || >= 3.7.0-beta but none is installed. You must install peer dep
endencies yourself.
npm WARN acorn-jsx@5.2.0 requires a peer of acorn@^6.0.0 || ^7.0.0 but none is installed. You must install peer dependen
cies yourself.

+ eslint-config-airbnb@18.1.0
+ eslint-plugin-react@7.19.0
+ eslint-plugin-jsx-a11y@6.2.3
+ eslint@6.8.0
+ eslint-plugin-react-hooks@2.5.1
+ eslint-plugin-import@2.20.2
added 4 packages from 1 contributor, removed 9 packages, updated 13 packages and audited 1030231 packages in 25.464s

50 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities

Successfully created .eslintrc.json file in /mnt/d/Google_Drive/Microverse/6.React/react-calculator
```

### Install Jest

```
$ npm install --save-dev jest

+ jest@25.2.6
added 497 packages from 192 contributors, removed 7 packages, updated 38 packages, moved 1 package and audited 1279329 p
ackages in 40.337s

60 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```

### Setup Babel ESlint

```
$ npm install eslint babel-eslint --save-dev
+ eslint@6.8.0
+ babel-eslint@10.1.0
added 4 packages from 4 contributors, removed 7 packages, updated 2 packages and audited 1030312 packages in 12.124s

59 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
```
