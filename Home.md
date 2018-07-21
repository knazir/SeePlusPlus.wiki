# Introduction to See++
This wiki contains information about the See++ project. Below, you will find instructions for installing and running the tool. The links in the sidebar will help familiarize you with the infrastructure and codebase.


## What is See++?
See++ is a C++ memory visualization tool designed to help students in Stanford University's CS106B (a CS2 course). Specifically, See++ helps students understand recursion, pointers, and linked data structures by visualizing memory step by step. For more information, please see our [README](https://github.com/StanfordCS194/SeePlusPlus).


## IDE
We develop using the WebStorm IDE. You can get a free educational license if you have access to a `.edu` email or buy a license yourself. That being said, any text editor should work fine.

If you plan to use WebStorm, you can follow [this guide](https://www.jetbrains.com/help/webstorm/eslint.html) to set up the linter, ESLint using our provided configuration (`.eslintrc` in the `frontend` directory).


## Node and NPM
You will need Node.js and NPM (Node Package Manager) to manage the project's dependencies. We recommend installing both through Homebrew, which you can install by following the instructions [here](https://brew.sh/).

Once Homebrew is installed, you can install Node and NPM through the commands:
```bash
brew install node
brew install npm
```


## Getting the Code
You can clone our Github repository with the command:
```bash
git clone https://github.com/StanfordCS194/SeePlusPlus.git
```
You can open the cloned directory in WebStorm through `File > Open`.


## Developing Locally
The backend is hosted at https://seepluspl.us/ and we highly recommend *not* running it locally. That being said, you can try to run it locally by mimicking the setup detailed in the [backend documentation](https://github.com/StanfordCS194/SeePlusPlus/wiki/Backend).


To set up the frontend for local development, run the following commands from the top-level directory:
```bash
cd frontend
touch .env
echo "REACT_APP_NODE_ENV=\"development\"" >> .env
echo "REACT_APP_API_URL=\"https://seepluspl.us\"" >> .env
npm install
```
This will create a configuration file and install all dependencies through NPM. Once this is done, you can run the frontend with the command:
```bash
npm start
```
It should automatically open your default browser to http://localhost:3000, or you can navigate there yourself. Any changes you make to the files will automatically refresh the web page.


## Architecture
Below is a diagram showing the basic flow of the App as well as its architecture:
![Architecture Diagram](https://i.imgur.com/d81vqWE.png)


## Contributing
To develop locally, use the following steps:
  1. Fork the repository or create a new branch
  2. Run the linter using the command `npm run lint` and fix any issues
  3. Commit and push your changes
  4. Open a pull request against the master branch, detailing your proposed changes 

If you are creating a new branch, the following is an example workflow:

```bash
git checkout -b <BRANCH_NAME>
npm run lint
git add .
git commit -m "<COMMIT_MESSAGE>"
git push --set-upstream origin <BRANCH_NAME>
```
