# Directory Structure
```bash
frontend
├── node_modules          # Dependencies installed via npm
├── public                # Static files that will be fetched normally
│   ├── css               # CSS files
│   │   └── codemirror    # CodeMirror-specific CSS files (not ours, we jammed it in here)
│   └── img               # Images
└── src                   # All of our JavaScript code (essentially how the entire site works)
    ├── components        # General React components
    ├── editor            # Anything related to rendering the editor pane
    ├── models            # JavaScript classes for representing and processing program traces from the backend
    ├── samples           # Sample code that we import directly into the editor pane
    ├── utils             # Useful classes
    └── visualization     # Anything related to rendering the visualization pane
```

# More detailed overview
* `node_modules`: managed by [npm](https://www.npmjs.com/) along with `package.json` and `package-lock.json`. Do NOT edit.
* `public`
  * `css`: most css changes should involve modifying `main.css` except changes to the text editor, which should go in `codemirror.css`
  * `img`: site branding logos
* `src`
  * `components`
    * [`DomCard.jsx`](https://github.com/StanfordCS194/SeePlusPlus/wiki/DomCard) has the code to make new components on the screen (such as the output box, text editor, and the stack/heap big visualization box). 
    * `LoadingSpinner.jsx` is the spinner used while querying the backend for the visualization.
  * `editor`
    * `Ide.jsx`: The [IDE](https://github.com/StanfordCS194/SeePlusPlus/wiki/IDE) is comprised of a [CodeMirror](https://codemirror.net/) text editor along with the buttons to control visualization.
  * [`models`](https://github.com/StanfordCS194/SeePlusPlus/wiki/Frontend-Models)
    * `ProgramTrace.js`: The model for the entire trace. A trace is an array of `TraceSteps`.
    * `StackFrame.js`: The model for each stack frame, which contains local variables. A `TraceStep` has one or more `StackFrames`
    * `TraceStep.js`: An individual step in the trace. It contains fields for the stack frames, global variables, and heap variables for one step in the visualization.
    * `Variable.js`: An abstraction of an individual variable, which has a type, name, and location. 
  * samples
    * `StarterCode.js`: The starter code that displays in the text editor upon loading the site
  * utils 
    * `Api.js`: The API for communicating with the backend
    * `Utils.js`: utility functions for creating maps and arrays. You shouldn't edit existing functions.
    * `VisualConstants.js`: Constants that define the sizes and colors of the visualization. If you’d like to change the look of the Visualization, you can do so by editing constants in this file. Check with Lucy first.
    * [`VisualizationTool.js`](https://github.com/StanfordCS194/SeePlusPlus/wiki/Visualization-Tool): The helper functions to determine the size, layout, and look of the cards in the visualization. Critically, this file also has global variables for the visualization.
  * [`Visualization`](https://github.com/StanfordCS194/SeePlusPlus/wiki/Visualization)
    * `Output.jsx`: Output displays the output (either `stderr` or `stdout`) at that point in the visualization. The information displayed is stored in the `ProgramTrace` and passed in as a child through `App.jsx`. 
    * `StackFrameCard.jsx`: The visualization for a `StackFrame`.
    * `VariableCard.jsx`: The visualization for a `Variable`.
    * `Visualization.jsx`: The file that controls rendering of the entire visualization. It is comprised of `StackFrameCards` and `VariableCards`.
  * `App.jsx`: This is the main file for the entire web app. The `App` contains the program trace, coordinating responses from user input in the IDE through the methods under the State Management comment. It also ensures the main components (visualization, IDE, and output) are rendered properly with the methods under the Dom Elements comment.