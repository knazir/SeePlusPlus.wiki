The frontend's Model directory contains our interpretation of the data from API calls. If you’d like to add something to a particular model, you must first determine the shape of the information from the API. To do so, you can examine the variable trace in the console on the seepluspl.us website. From there, you can generally parse it into the respective model.


### Variable
Each variable has a specific cType, which corresponds to the following: DATA is a simple type, ARRAY (which is deprecated), STRUCT_ARRAY is an array, and STRUCT is a non-simple type (object or struct).

Generally, variable display and value depend on their cType. If you’d like to change the text displayed in the “body” of the variable card, you can do so through the getValue method; similarly, changing the title involves editing the toString() method.

Variables also know if they are freed (when they’re an array of length 0) or orphaned (due to methods originally called in ProgramTrace. Strings are special-cased, as they can be represented in multiple ways.

Variables know their location in memory and corresponding stack frame (if a local variable). More importantly, if they are pointers, they know the Variable they point to. The value of the variable is setup according to the variable’s type in the method _setupValue.


### Stack Frame
The stack frame is similar to a variable card but represents a single stack frame. As such, it includes a map of local variables (name to Variable object), the name of the corresponding function (which must be edited with a fancy regex in getFuncName()), and information about whether that frame should be expanded or not. We made the design choice that only the active stack frame (i.e. the one on top of the stack) and those stack frames with variables passed by reference to the active stack frame should be expanded, though a user can click to expand or close a stack frame, if desired.


### Trace Step
The TraceStep has an array of stack frames (stored in the stack instance variable), as well as maps of global variables (from variable name to Variable object) and heap variables (from address to Variable object). Importantly, a trace step may not have values for these fields if it encountered an exception (a crash or compiler error), so use the helper method encounteredException() before rendering or modifying a TraceStep. You can look at any of the setup methods in ProgramTrace.js as an example.


### Program Trace
A ProgramTrace is an array of TraceSteps and represents the data received from the backend. The program trace controls which TraceStep of the program is visualized by modifying the traceIndex instance variable. The buttons under the IDE correspond to actions in the program trace (i.e. modify the traceIndex). 

The ProgramTrace constructor also initializes information about which variables have been orphaned, which stack frames should be expanded, and where pointers point to for each TraceStep. When expanding a stack frame, you must do so from the ProgramTrace so that those changes may persist on future steps.
