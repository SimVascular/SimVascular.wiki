# Creating a Smooth PolyData Surface

Directly after creating a PolyData model from 2D segmentations, there are sharp junctions where vessels intersect. This is unrealistic of true vasculature, and we need to remove these features. We use both global surface remeshing and a series of local surface manipulation techniques to obtain a more realistic, natural junction between vessels.

## Global Surface Remeshing

After uniting two PolyData objects, there are usually poor quality triangles at the junction because of a re-triangulation operation that is necessary to create a watertight surface where the two objects intersected. A global surface remeshing will remove such poor quality elements and provide a more uniform element quality across the entire PolyData surface. This will both improve the quality of the surface but also improve the success of the following manipulation operations. 

In the SV Modeling Tab, go to "Global Ops"->"Remesh". Click "Estimate Size" to guess a mesh edge size that may be suitable for your model, and click "Remesh". 

## Local Decimation

After remeshing, and sometimes just in general, there are a large number of points used to represent our PolyData surface. Though this can help resolve our surface exactly, the large number of points makes it difficult for surface manipulation algorithms such as surface smoothing to have a significant effect. Thus, we can perform a surface decimation which attempts to retain the original surface as much as possible while decreasing the number of points and elements on the surface. You will need to judge whether decimation needs to be performed on the model. To visualize the elements of the surface, right click on the model in the SV Data Manager and select "Show/Hide Edges". Typically, we also want to perform this operation only locally, to decrease the number of elements only on the walls of our surface or in a specific region.

In the SV Modeling Tab, go to "Local Ops"->"Decimation". The "Target Rate" specifies what percentage of the number of surface elements to remove. If there are 100 elements on the surface, and a target rate of .25 is given, 25 elements will be removed. 

## Local Smoothing

Smoothing algorithms move points on the surface in an attempt to decrease sharp curvatures of the surface. The most basic smoothing technique is a laplacian smoothing where each point on the surface gets moved to the average of all the points that it is connected to via an edge. Though this works well in smoothing the surface, this also results in what as known as mesh shrinkage. In order to counteract the mesh shrinkage, a custom constrained smoothing algorithm helps to retain the original volume of the surface while still decreasing sharp curvatures of the surface. We still want to retain the sharp edge at the inlets and outlets for boundary condition application though, so the smoothing algorithm is also usually performed locally.

In the SV Modeling Tab, go to "Local Ops"->"Cstr. Smoothing". On the first iteration of the constrained smoothing, a laplacian smoothing is performed, and then for all subsequent iterations, a new position for the nodes is given through an optimization between the original node locations and the smoothed node locations. Thus, more than one iteration is necessary for this algorithm is to work well. The constraint factor tells the algorithm whether to weight the original node locations more or the smoothed node locations. 1.0 will push it more towards the original surface. Three to four iterations works well with a 0.2 constraint factor. 

## Local Subdivision

Subdivision gives the ability to smooth a surface by increasing the number of nodes and elements on the surface. Linear subdivision does little in the way of actually smoothing because it just adds points to the current element's planes; however, <a href="https://graphics.stanford.edu/~mdfisher/subdivision.html">loop subdivision</a> follows a set of rules that tend to smooth the geometry. Though this works well, the complexity of the surface increases quickly.

In the SV Modeling Tab, go to "Local Ops"->"Loop Subdivision". Choose one iteration and run the subdivision algorithm.To visualize the elements of the surface, right click on the model in the SV Data Manager and select "Show/Hide Edges". When you run a subdivision algorithm, you will see the number of elements increase drastically. 

## Order of Operations

Based on past experience, the follow set of operations tend to provide a smooth resulting surface. Feel free to add in additional operations, switch around the order of operations, but start with this to get an understanding for the operations.

1. Global Surface Remeshing (use estimated mesh edge size for first attempt, refine or coarsen if needed).

2. Local Surface Decimation (select all walls, 0.05 to 0.25 target rate depending on how complex the surface).

3. Local Surface Constrained Smoothing (select all walls, 3 to 4 iterations with 0.2 constrain factor).

4. Local Surface Decimation (select all walls, 0.05 to 0.25 target rate depending on how complex the surface).

5. Local Surface Constrained Smoothing (select all walls, 3 to 4 iterations with 0.2 constrain factor).

6. Local Surface Loop Subdivision (select all walls, 1 or 2 iterations).

7. Global Surface Remeshing (use same mesh edge size as in step 1).
