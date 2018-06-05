# Overall Layout
* Code editor is displayed on left side, and visualization and stdout/errors are displayed on right side
  * Rationale: This provides a clear separation of input and output.
* Input side and output side are displayed according to the golden ratio, with the output side being greater
  * Rationale: The golden ratio is aesthetically pleasing, and the output side is bigger because visualizations are the primary focus of our product
* Font is Menlo
  * Rationale: We want a monospace font (to play well with code) that is easy to read. Menlo is also among the more approachable (and less technically scary) fonts.
* All main components are displayed in rounded card formats with titles in a half round box.
  * Rationale: Clear separation of title and content (especially important for visualizing variable names and their values), and an approachable aesthetic. This also gives our product a distinctive look.
* Non-invasive branding (no explicit logo displayed, just small text at the bottom), single page layout
  * Rationale: This achieves simplicity, minimizing distractions and confusion for users.
* Color scheme is a custom created Cubehelix pallete
  * Rationale: Cubehelix palletes offer uniformity and consistency, while maintaining values that degrade well to grayscale.

# Code Editor
* CodeMirror for syntax highlighting
  * Rationale: allows users to easily edit or create code; also makes it easier to read and thus understand the code
* Editing is disabled during visualization
  * Rationale: since the code is only sent to the backend when clicking “visualize code”, we thought it’d be disorienting for students to edit the code as it was visualized and not have those changes reflected in the visualization (similar to how editing code can interfere with a traditional debugger)

# Code Step Through Buttons
* Relevant line is highlighted, and code editor jumps to the relevant part of the code that is being visualized
  * Rationale: Visually easy to compare the code to the output on the screen
* Crashes do not stop visualization
  * Rationale: Upon crashing, users might want to retrace their steps to determine what happened
* Jump to beginning/end
  * Rationale: Easy way to navigate the code without having to step through as many frames; easily lets a user “redo” a visualization