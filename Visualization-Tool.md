`VisualizationTool` is comprised of static variables and methods to control the state of the visualization as well as helper methods that aid in the creation and layout of `Variable` and `StackFrameCards`. Using static variables allows us to access information about the visualization state across multiple components at any point. In all honesty, it may have been better to use something like Redux here, but we didn't. Due to the diverse nature of this file, we will describe these functions separately.

## Creation and Layout of Cards

Methods such as `getVariableCardDimensions` and `getStackFrameDimensions` take in a variable or stack frame and output the width and height of the card. These methods are used in `VariableCard` and `StackFrameCard`, respectively.

The color of a `VariableCard` or `StackFrameCard` is determined by the `getColor` method, which in turn uses constants from the `VisualizationConstants.js` file.

Components (either `VariableCards` or `StackFrameCards`) are laid out with the `layoutNodes` method, which returns an (x, y) pair for every component. Layouts can either be as columns or rows.

The Heap nodes are laid out using [Dagre](https://github.com/dagrejs/dagre/wiki), which will calculate the best x and y values for the graph. We use basic heuristics to connect the components to ensure a vertical layout.

## Maintenance of State

`VisualizationTool` also contains information about the arrows (to ensure that arrows are drawn on top of everything else) and which `VariableCards` have been drawn. Arrows should be cleared before an attempt to rerender is made (if you see a bug with arrows persisting too long, check when you call `clearArrowComponents()`). In lieu of immediately drawing the arrows in the `VariableCard`, we instead add the desired arrow to our `arrowComponents`, and `Visualization.js` draws them separately (and last).

Additionally, `VisualizationTool` must also track where `VariableCards` are located on the screen so that arrows can be drawn correctly. It does so through the `componentsByAddress` field, and each variable should be registered using the `registerComponents` method.