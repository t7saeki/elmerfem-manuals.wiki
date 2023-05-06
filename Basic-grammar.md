
# Structure of SIF
As described in Section 2.2 of Elmer Solver Manual,

- SIF is a collection of keyword commands. A keyword command sets the value of the keyword with equal sign. 
- Keyword commands are organized into different sections.

Elmer Solver Manual listed 11 sections which can be used in SIF. However, Header section is very different from others as:
- Header section should be the first section in SIF. 
- Keyword commands of Header section do not include equal sign. 
- Keyword commands of Header section can be written before Header section without inline format.

These are due to the parse process by ElmerSolver (more specifically, LoadInputFile function in [ModelDescription.F90](https://github.com/ElmerCSC/elmerfem/blob/devel/fem/src/ModelDescription.F90) ) and that's why there are some test SIFs which start with `CHECK KEYWORDS "Warn"`. (For example, https://github.com/ElmerCSC/elmerfem/blob/devel/fem/tests/1dtests/1d.sif.) 

Run Control section is not listed in the Elmer Solver Manual, but is useful to run multiple simulations changing parameters as discuss in https://www.elmerfem.org/forum/viewtopic.php?t=7069.

# Data types

Elmer Solver Manual listed 5 data types for general use. They are:
- _Real_
- _Integer_
- _Logical_
- _String_
- _File_

Each command in SIF has to specify the data type like `Density = Real 1000.0`, but the data type can be omitted when the keyword is listed in SOLVER.KEYWORDS.
However, keywords in Header section are unusual as described avobe. They do not need data type when they are used in SIF. If you include type information for these keywords in Header section, it will end up with an error. 

# Case-sensitivity

When Elmer Solver loads a SIF, all the keywords and _String_ values are converted to lowercases (in ReadAndTrim function in [GeneralUtils.F90](https://github.com/ElmerCSC/elmerfem/blob/devel/fem/src/GeneralUtils.F90)). Therefore, keywords and string values in SIFs are case-insensitive. For example, `Simulation Type = "Steady State"` can be replaced with `simulation type = "steady state"` or even `sImuLAtIoN tYPE = "sTEaDY sTATe"`as discussed in https://www.elmerfem.org/forum/viewtopic.php?p=27032#p27032. Because of that, keywords and string values in error messages in solver log file is written in lowercase.

_File_ values are used to specify file or directory, and maintain their letter case when the value is double-quoted. If _File_ values are specified without double-quotation marks, they are also converted to lowercase by ElmerSolver. For example, `Simulation :: Post File = Case.SIF` saves the result in _case.sif_ while `Simulation :: Post File = "Case.SIF"` saves the result in _Case.SIF_. (This tricky behavior may cause problems in OSs where file path is case-sensitive.)

# Double quotation marks

_String_ values are typically double-quoted in SIF, but they work without the double quotation marks. For example, `Simulation Type = "Steady State"` can be replaced with `Simulation Type = Steady State`. 
_File_ values are also typically double-quoted in SIF. If _File_ values are specified without double-quotation marks, they will be converted to lowercase by ElmerSolver as described above.

On the other hand, MATC expressions always have to be double-quoted like:
```
Density = Variable Temperature
  MATC "1000*(1-1.0e-4*(tx-273))"
```

