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