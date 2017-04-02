### MapDataDrawer
-------------------

|Method Summary| |
|-----------------|---|
|int|*findMinValue()*| 
|   |Find the min value in the entire grid|
|int|*findMaxValue()*|
|   |Find the min value in the entire grid|
|int|*indexOfMinInCol(int column)*|
|   |Perform the index of the row with the lowest value in the given column for the grid|
|void|*drawMap(Graphics g)*|
|    |Draws the grid using the given Graphics object|
|int|*drawLowestElevPath(Graphics g, int row)*|
|   |Find a path from West-to-East starting at given row|
|int|*indexOfLowestElevPath(Graphics g)*|
|   |Find the index of the starting row for the lowest-elevation-change path in the entire grid|

|Method Detail||
|---|---|
|*findMinValue*|**Returns:**|                            
|int findMinValue()|The min value in the entire grid|
|     Find the min value in the entire grid||
|*findMaxValue*|**Returns:**|
|int findMaxValue()|The max value in the entire grid|
|     Find the max value in the entire grid||
|*indexOfMinInCol*|**Parameters:**|
|int indexOfMinInCol(int col)|col - the column of the grid to check|
|     Perform the index of the row with the lowest value in the given column for the grid|**Returns:**|
||The index of the row with the lowest value in the given col for the grid|
|*drawMap*|**Parameters:**|
|void drawMap(Graphics g)|g - Graphics object|
|     Draws the grid using the given Graphics object||
|*drawLowestElevPath*|**Parameters:**|
|int drawLowestElevPath(Graphics g, int row)|g - Graphics object| 
||                                             row - number of row that need to start to draw|
|     Find a path from West-to-East starting at given row|**Returns:**|
||The total change in elevation traveled from Westto-East|
|*indexOfLowestElevPath*|**Parameters:**|
|int indexOfLowestElevPath(Graphics g)|g - Graphics object|
|     Find the index of the starting row for the lowestelevation-change path in the entire grid|**Returns:**|
||The index of the starting row for the lowestelevation-change path in the entire grid|