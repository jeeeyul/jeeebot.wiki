**Jeeebot** can be integrated with Xcode gracefully. It can recognize inputs and output from Xcode build settings.

[![Integration with XCode](images/integration.png)](images/integration.png)

Generated header files should be required to compile other source files,
So move script phase to above compilation phase.

Xcode will invoke **Jeeebot** when it build what if there are changes from input files.