# Development Environment
-------------------------
### IDE
We develop using the WebStorm IDE. You can get a free educational license if you have access to a `.edu` email or buy a license yourself.

You can follow [this guide](https://www.jetbrains.com/help/webstorm/eslint.html) to set up the linter, ESLint.


### Node and NPM
You will need Node.js and NPM (Node Package Manager) to manage the project's dependencies. We recommend installing both through Homebrew, which you can install by following the instructions [here](https://brew.sh/).

Once Homebrew is installed, you can install Node and NPM through the commands:
```bash
$ brew install node
$ brew install npm
```

# Getting the Code
------------------
You can clone our Github repository with the command:
```bash
$ git clone https://github.com/StanfordCS194/SeePlusPlus.git
```

You should open the project in WebStorm through the option to import from version control. We use Git as our version control; you should learn how to use the command-line interface as well as the WebStorm integration.


# Running the Project

From the main directory (SeePlusPlus), you should do the following steps:
```bash
cd frontend
npm install
npm start
```

You can then travel to localhost:3000 in a browser of your choice to see the local build of the project.


# Understanding the Code Directory System

## backend
TODO: Kashif

## docs
codeSamples: c++ code snippets used for testing and demoing
img: images of our team members [PLACE YOUR PHOTO HERE] and update the readme accordingly

## frontend
node_modules: managed by npm along with package.json and package-lock.json. Do NOT edit.
public
css: most css changes should involve modifying main.css except changes to the text editor, which should go in codemirror.css
img: site branding logos
src
components
DomCard.jsx has the code to make new components on the screen (such as the output box, text editor, and the stack/heap big visualization box). 
LoadingSpinner.jsx is the spinner used while querying the backend for the visualization.
editor
Ide.jsx: The IDE is comprised of a CodeMirror text editor along with the buttons to control visualization.
models
ProgramTrace.js: The model for the entire trace. A trace is an array of TraceSteps.
StackFrame.js: The model for each stack frame, which contains local variables. A TraceStep has one or more StackFrames
TraceStep.js: An individual step in the trace. It contains fields for the stack frames, global variables, and heap variables for one step in the visualization.
Variable.js: An abstraction of an individual variable, which has a type, name, and location. 
samples
StarterCode.js: The starter code that displays in the text editor upon loading the site
utils 
Api.js: The API for communicating with the backend
Utils.js: utility functions for creating maps and arrays. You shouldn’t edit existing functions.
VisualConstants.js: Constants that define the sizes and colors of the visualization. If you’d like to change the look of the Visualization, you can do so by editing constants in this file. Check with Lucy first.
VisualizationTool.js: The helper functions to determine the size, layout, and look of the cards in the visualization. Critically, this file also has global variables for the visualization.
Visualization 
Output.jsx: Output displays the output (either stderr or stdout) at that point in the visualization. The information displayed is stored in the ProgramTrace and passed in as a child through App.jsx. 
StackFrameCard.jsx: The visualization for a StackFrame.
VariableCard.jsx: The visualization for a Variable.
Visualization.jsx: The file that controls rendering of the entire visualization. It is comprised of StackFrameCards and VariableCards.
App.jsx: This is the main file for the entire web app. The App contains the program trace, coordinating responses from user input in the IDE through the methods under the State Management comment. It also ensures the main components (visualization, IDE, and output) are rendered properly with the methods under the Dom Elements comment.


# Committing your First Code

We use Github’s Pull Request system to ensure that our code is top quality. You should run npm lint (from the frontend directory) before committing. Tag the owners of that module to review your code, and be receptive to their feedback.

git checkout -b <BRANCH_NAME>
git diff // make sure the changes are what you intended
git add .
git commit -m "<MESSAGE>"
git push --set-upstream origin <BRANCH_NAME>
Open https://github.com/StanfordCS194/SeePlusPlus.git, and create the PR

To see suggestions for code to work on, see our TODOs or our prioritization list.


# Deploying Globally
TODO: Kashif
