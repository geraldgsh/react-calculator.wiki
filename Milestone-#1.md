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