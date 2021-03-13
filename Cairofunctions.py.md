This contains all my PyCairo objects and functions. 

# Objects

|Object|Description|
|-|-|
|Point|These are used like vectors. Used to describe coordinates, locations, unit vectors, etc.|
|Transform|These are 2 Dimensional linear transformations. When multiplied with a point, they output the transformed point.|
|Context|This contains most of the code that draws to the cairo context.|
|Coordinate Grid|This objects contains the Coordinate Grid. To plot, you need to define a coordinate grid.|
