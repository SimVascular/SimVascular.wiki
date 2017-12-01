# Creating a SV Model that can be Imported into a CAD Package

There are two model types available in SimVascular: PolyData and OpenCASCADE.

A PolyData is a triangulated surface which is a discrete format consisting of points and connectivity as triangles. This format is typically saved as a .vtp or .stl. There is currently no easy way to convert from a triangulated surface into a usable CAD model. I think SolidWorks has a conversion tool that converts every single triangle into its own CAD surface (non-uniform rational b-spline surface). Thought this may convert into some sort of a CAD model, I'm not sure if you would be able to use it for anything.

An OpenCASCADE model is a non-uniform rational b-spline surface, and thus will be importable and usable in a CAD framework. Save the OpenCASCADE model as a .step or .iges file. In this format, the model should be importable into SolidWorks or another CAD framework.