# Importing Models into SimVascular

These are instructions for creating a SimVascular model from a model segmented in a framework outside of SimVascular. There are two methods: 
1.	Importing a general triangulated surface into SimVascular. 
2.	Importing multiple segmented geometries or vessels and using SimVascular to unite them into a complete model.

## Importing a general triangulated surface into SimVascular

1.	Use the open source application ParaView to open the model. Use the “Triangulate” filter, and then save as “.stl” or “.vtp”.

2.	In SimVascular,  right click on “Models” in the Data Manager. Choose “Import Solid Model”. Navigate to and select the “.stl” or “.vtp” you just saved.

3.	Open up the SV Modeling module in SimVascular by clicking on the “SV Modeling” icon in the navigation bar or double clicking on the model you just imported. 

4.	Choose an extraction angle and click on “Extract Faces”. This generates faces (clusters of triangles), based on separation angles between the triangle normals. A lower angle will generate more faces. 

5.	Make sure caps are completely separated from other faces on the surface. Sometimes, a very low angle is necessary to make this happen. 

6.	Move your pointer over the caps in the 3d window and press “s”. This will highlight the face in the face list. “Delete” each of the caps by highlighting them in the “Face List” and clicking the “Delete” button. 

7.	Extract faces again but with a separation angle of 90 degrees. This should create one wall surface.

8.	Click “Fill Holes w. IDs”. This will fill the hole at each of the caps and create a face for them. 

9.	Select all the caps and do a local linear subdivision on each of the caps (usually 1 will suffice). The surface remesher needs points on every surface, and the fill holes filter does not by default add points on the surfaces it just filled.

10.	Do a global surface remeshing in the “Global Ops” portion of the SV Modeling module (This really helps improve the quality of the triangulated surface and greatly improves the probability of being able to create a mesh in the SV Meshing module).

11.	Do any other surface modification, face classification, and face naming necessary before taking to the SV Meshing module.

## Importing a series of segmentations or disconnected surfaces into SimVascular

1.	If your segmentations are not in a “.vtp” format, use the open source application ParaView to open the model. Use the “Triangulate” filter, and then save as “.vtp”.

2.	In SimVascular, right click on “Segmentations” in the Data Manager. Choose “Import Segmentations”. You can import as many vessels as you would like here in vtp format.

3.	Now right click on “Models” in the Data Manager and choose “Create Model”. Double click on the created model to open up the SV Modeling module. Click on “Create Model” in the top right corner.

4.	Select all the vessels of interest to be a part of the model and click “OK”.

5.	SimVascular will Boolean these vessels together. This step should eliminate overlapping portions of the separate surfaces. To visualize the newly created model, make sure to uncheck the Segmentations. 

6.	If there were holes in the imported segmentations, click “Fill Holes w. IDs”. This will fill the hole at each of the caps and create a face for them. 

7.	Select all the caps and do a local linear subdivision on each of the caps (usually 1 will suffice). The surface remesher needs points on every surface, and the fill holes filter does not by default add points on the surfaces it just filled.

8.	Do a global surface remeshing in the “Global Ops” portion of the SV Modeling module (This really helps improve the quality of the triangulated surface and greatly improves the probability of being able to create a mesh in the SV Meshing module).

9.	Do any other surface modification, face classification, and face naming necessary before taking to the SV Meshing module.




_ Note: Before creating your volume mesh, ensure there are no skewed/very small surface triangles. This will create an “intersecting facets” error in TetGen meshing module. Do this, by right clicking on the model in the Data Manager and selecting “Show/Hide Edges” and inspecting your model. _






