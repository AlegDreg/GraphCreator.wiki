-- HOW TO USE--

## 1. Initialize the "Graph" class using one of the constructors.
For example:
```c#
Graph graph = new Graph(
  num: vs, //array of points
  path: System.IO.Directory.GetCurrentDirectory() + @"\img.jpg", //the path to save the graph
  color: System.Drawing.Color.Blue, //graph line color
  dash: System.Drawing.Color.Red, //color of dotted lines
  text: System.Drawing.Color.Green);//text color
```
## 2. Call the "Create" method. The function returns True if the operation was successful.
```c#
  if (graph.Create())
    Console.WriteLine(graph.GetGraphPath());
  else
    Console.WriteLine("Error - " + graph.Excep.Message);
```
The path to the graph image can be obtained by the "GetGraphPath" function, if it was not specified in the constructor
