SimVascular Coding Standards and Guidelines
Contact: Adam Updegrove, updega2@berkeley.edu
Doc date: June 6, 2016

Coding Conventions

	Coding in a consistent style eases shared development. All code that is contributed to SimVascular must conform to the following style guidelines.  Exceptions are permissible, following discussion in code review.

1.	All code that is compiled into SimVascular by default must be compatible with SimVascular’s license.

2.	Copyright notices should appear at the top of header and implementation files.

------------------- OLD, needs to be adjusted for new SV ---------------------------

3.	All new module files should follow the following format : 
Derived module classes: cvNewnameModelname.h, cvNewnameModelname.cxx
 (i.e. for Parasolid, which is derived from the Solid Model module, cvParasolidSolidModel)

Module init files: cv_newname_modulename_init.h, cv_newname_modulename_init.cxx
(i.e. for Parasolid, it is cv_parasolid_solidmodel_init
              Module utility files: cv_newname_modulename_utils.h
              cv_newname_modulename_init.cxx
              (i.e. for Parasolid, it is cv_parasolid_solidmodel_utils

4.	New additional modules and derived modules should be placed according to this:
New modules: A new directory with the category should be placed under source. Then a sub directory should be created underneath the category for the abstract base class (i.e . Source->Model->SolidModel)
New derived module classes:  A new directory underneath the category should be created for the derived class implementation (i.e. Source->Model->PolyDataSolidModel).
-----------------------------------------------------------------------------------------------------
5.	Only one public class per class header file. Internal helper classes may be forward declared in header files, but can then only be defined in implementation files, ie using the PIMPL idiom.
Rationale: helpful when searching the code and limits header inclusion bloat that slows compilation time.
6.	Class names and file names must match, class names must be unique.
Rationale: helpful when searching the code, includes are flattened at install.
7.	The indentation style is the "Allman" style.  The curly brace (scope delimiter) is placed on the following line and is not indented. The following code is indented two spaces.
void myfunction(int param)
{
  code;
}
Rationale: Readability and historical
8.	Conditional clauses (including loop conditionals such as for and while) must be in braces below the conditional.
Ie, instead of if (test) clause or if (test) { clause }, use
if (test)
{
  code;
}
Rationale: helpful when running code through a debugger
9.	Two space indentation. Tabs are not allowed. Trailing whitespace is not allowed.
Rationale:  Removing tabs ensures that blocks are indented consistently in all editors.
10.	Only alphanumeric characters in names. Use capitalization to demarcate words within a name (i.e., camel case). Preprocessor variables are the exception, and should be in all caps with a single underscore to demarcate words.
Rationale: Readability

11.	Try to always spell out a name and not use abbreviations except in cases where the shortened form is obvious and widely understood.
Rationale: Readability, self-documentation

12.	Following the copyright notice, the name, purpose,  and author information should be provided
/** \class classname – one line description
 *  \brief short description
 *  \author name
 *  \author email
 *  \author affiliation
 *  \author website
 *  \details larger description if necessary
*/
Rationale: Doxygen generated documentation uses this to describe each class.
13.	Above each  function in the header file, provide the description of the function, the input parameters,  return, and any other notes.
/** \brief description of function
 *  \param one for each parameter and description
 *  \return description of return 
*/
If additional details need to be provided, provide the details of the function above the function in the implementation file.
/**
*  \details If any other info, add here
*/
Rationale: Doxygen generated documentation uses this to generate info.

14.	Use "this->" inside of methods to access class methods and instance variables.
Rationale: Readability as it helps to distinguish local variables from instance variables.

15.	Include statements in implementation files should generally be in alphabetical order, grouped by type. For example, SV includes first, system includes, STL includes, and VTK includes.
Rationale: avoid redundant includes, and keep a logical order.

16.	Do not use 'id' as a variable name in public headers, also avoid ‘min’, ‘max’, and other symbols that conflict with the Windows API.
Rationale: ‘id’ is a reserved word in Objective-C++, and against variable name rules. ‘min’, ‘max’, and less common identifiers listed in Testing/Core/WindowsMangleList.py are declared in the Windows API.

17.	Eighty character line width is preferred.
Rationale: Readability

18.	Method definitions in implementation files should be preceded by // followed by 78 “-“ characters. 
Rationale: Readability


