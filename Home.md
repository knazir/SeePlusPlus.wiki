# Introduction to See++
This wiki contains information about the See++ codebase. Below, you will find instructions for installing and running the code base, and the links on the side will help familiarize you with the code.

## What is See++
See++ is a C++ memory visualization tool designed to help students in CS106B (a CS2 course). Specifically, See++ helps students understand recursion, pointers, and linked data structures by visualizing memory step by step. For more information, please see our [README](https://github.com/StanfordCS194/SeePlusPlus).

## Installing the Software

Our IDE of choice is [WebStorm](https://www.jetbrains.com/webstorm/), which you should install using a free educational license (if a student) or with your own money (else). Upon installing WebStorm, you should also set up our Linter, [ESLint](https://www.jetbrains.com/help/webstorm/eslint.html).

You should also install [NPM](https://www.npmjs.com/get-npm). We suggest developing on a UNIX-based machine. You can install NPM through the command `pip install npm`. If you don’t have pip, you can get pip with through [brew](https://brew.sh/) with the command `brew install pip`.

## Getting the Code

You can clone our Github repository with the command: 
```
git clone https://github.com/StanfordCS194/SeePlusPlus.git
```

You should open the project in WebStorm through the option to import from version control. We use Git as our version control; you should learn how to use the [command-line interface](https://git-scm.com/book/en/v2/Getting-Started-The-Command-Line) as well as the [WebStorm integration](https://www.jetbrains.com/help/webstorm/using-git-integration.html).

## Running the Project

From the main directory (SeePlusPlus), you should do the following steps:

```
cd frontend
npm install
npm start
```

You can then travel to [localhost:3000](http://localhost:3000) in a browser of your choice to see the local build of the project.

## Committing Code

We use Github's [Pull Request](https://help.github.com/articles/about-pull-requests/) system to ensure that our code is top quality. You should run `npm start lint` (from the `frontend` directory) before committing. Tag the owners of that module to review your code, and be receptive to their feedback.

```
git checkout -b <BRANCH_NAME>
git diff // make sure the changes are what you intended
git add .
git commit -m "<MESSAGE>"
git push --set-upstream origin <BRANCH_NAME>
```
Open [https://github.com/StanfordCS194/SeePlusPlus.git](https://github.com/StanfordCS194/SeePlusPlus.git), and create the PR.

To see suggestions for code to work on, see our [TODOs](https://drive.google.com/open?id=1C-snH7Wf-gY55WvJVhhx5M3SE4fKFhhMs89VQ-FoISw) or our [prioritization list](https://drive.google.com/open?id=1H-BtzpCO_jKuX-B85REsfOyo5EqcHVMdcljNX0WeQX8).
