# Visualization 

## Rationale for Konva
Konva is a JS framework for drawing to an HTML5 Canvas. We chose Konva as our visualization library for the following reasons:
* Seamless react bindings
* Highly perfomant
* Robust documentation
* Support for all the basic building blocks of our visualization (rectangles, dragging, text, arrows)
* Lightweight and not overloaded with many functionalities that we will not need

## Getting started with Konva
[This page](https://github.com/lavrton/react-konva) provides examples of how to use Konva with React. We follow this style of usage throughout our visualization code.
[This page](https://konvajs.github.io/api/Konva.html) links to the main source of Konva documentation. Keep in mind all the examples here will be in vanilla JavaScript, but the translation to React should be purely syntactical.

## Editing the Visualization
When you’re content with the model (see the associated [Model documentation](https://github.com/StanfordCS194/SeePlusPlus/wiki/Frontend-Models)), you can edit the visualization for the appropriate card (e.g. `VariableCard` or `StackFrameCard`), specifically focusing on the render method and editing the relevant information. The cards heavily rely on `VisualizationTool`, which provides the logic for the sizing and display of the actual cards. You should also make sure that the changes you’d like cannot just be executed with the Model; a good rule of thumb is that if you’d like the text to change, you should do so in the Model, but if you’d like to display more or fewer sub-cards, you will need to change the visualization cards.
Please note that all constants for the visualization should live in `VisualizationConstants`.