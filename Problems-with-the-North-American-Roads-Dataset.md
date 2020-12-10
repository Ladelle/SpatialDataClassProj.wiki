## Overview

The NA dataset we used has problems. Although it looks perfectly connected when viewed in QGIS, the network is in fact a forest of over 60,000 trees. This create a massive roadblock in our A05 project, as it made nearly 80% of cities unreachable from Los Angeles. If the next group working on this project wants to have any success progressing A05, this dataset needs to be fixed.

## Possible solutions

So far, we've discovered N problems with the dataset. \

1) There are roads that do not connect to each other. Instead, if you zoom in, you'll find the two segments barely miss each other by meters. These segments need to be repaired. 

2) Some roads that intersect other roads (not themselves) do not allow a pathing algorithm to jump from one road to the other at that intersection. This is possibly because, although the lines intersect at that point, there isn't a common coordinate at that intersection present in the two line segments. We tried remedying this by using the QGIS "Split Lines" algorithm, but tests did not suggest much of an improvement. An ultimate test would be to create an MST among all cities using the unsplit dataset for comparison against an MST using the split dataset. However, creating the MST would take over 70 hours of execution. 

3) The dataset is grossly disconnected. There are over 60,000 trees that were formed in that dataset. We don't have many suggestions on how to connect all the trees to each other. If a future research group were to try to fix this dataset, this should be the first thing they try to accomplish.

4) The dataset is too precise. We recommend reducing the precision of all coordinates to either 5 or 7 digits after the decimal point. Python can only track up to 15, at which point it will truncate. Why is this a problem? Well, if you desire to load a shapefile of this dataset into a Networkx graph, the graph-creation algorithm could create two different nodes for points that might as well be representing the exact same point. For example, the coordinates (1.000000000, 1.000000000) and (1.0000000001, 1.0000000001) represent the exact same point, but the individual who created the dataset did not maintain a measure of precision. As a result, networkx will create two different nodes for those two coordinates. Truncating all coordinates to 5 or 7 digits after the decimal point will eliminate this problem.