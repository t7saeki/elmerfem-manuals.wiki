
## Structure of SIF
As described in Section 2.2 of ElmerSolver Manual,

- SIF is a collection of keyword commands. A keyword command sets the value of the keyword with equal sign. 
- Keyword commands are organized into different sections.

An example of SIF contents is shown below. A section starts with the section name and end with `End` keyword. This example has a section `Simulation` which has three keyword commands.  Each keyword command has same format of `Keyword = Data_type Value`. For example, first keyword command sets an integer value of 4 to the keyword `Max Output Level`. Similarly, the second keyword command sets a string value "Cartesian" to the keyword `Coordinate System`.  The third one looks a little different because this keyword `Coordinate Mapping` is an array which has three integer components 1, 2 and 3, but still follows same format. 

```
Simulation
  Max Output Level = Integer 4
  Coordinate System = String "Cartesian"
  Coordinate Mapping(3) = Integer 1 2 3
End
```

ElmerSolver Manual listed 5 data types for general use. They are:
- _Real_
- _Integer_
- _Logical_
- _String_
- _File_

Each keyword command in SIF must specify the data type as described above, but the data type can be omitted when the keyword is listed in SOLVER.KEYWORDS file. (The location of SOLVER.KEYWORDS depends on your system. It is most likely /usr/local/share/lib/elmersolver in the case of Ubuntu, and Elmer_install_dir\share\elmersolver in Windows.) Because all the three keywords in the previous example are already listed in SOLVER.KEYWORDS, these can be omitted and the example can be reduced as below.

```
Simulation
  Max Output Level = 4
  Coordinate System = "Cartesian"
  Coordinate Mapping(3) = 1 2 3
End
```

ElmerSolver Manual listed 11 sections which can be used in SIF. However, Header section is very different from others as:
- Header section should be the first section in SIF.  
- Keyword commands of Header section do not include equal sign. 
- Keyword commands of Header section can be written before Header section without in-line style.
- Keyword commands of Header section should not include data type despite the fact that they are not listed in SOLVER.KEYWORDS. If you include data type for these keyword commands, it will end up with an error.

These are due to the parse process by ElmerSolver and that's why there are some test SIFs which start with `Check Keywords "Warn"`. (For example, https://github.com/ElmerCSC/elmerfem/blob/devel/fem/tests/1dtests/1d.sif.)  For more details, please check [Header section](./Header-section).

Run Control section is not listed in the ElmerSolver Manual, but is useful to run multiple simulations changing parameters as discuss in https://www.elmerfem.org/forum/viewtopic.php?t=7069.

## Case-sensitivity

When Elmer Solver loads a SIF, all the keywords and _String_ values are converted to lowercases (in ReadAndTrim function in [GeneralUtils.F90](https://github.com/ElmerCSC/elmerfem/blob/devel/fem/src/GeneralUtils.F90)). Therefore, keywords and string values in SIF are case-insensitive. For example, `Simulation Type = "Steady State"` can be replaced with `simulation type = "steady state"` or even `sImuLAtIoN tYPE = "sTEaDY sTATe"`as discussed in https://www.elmerfem.org/forum/viewtopic.php?p=27032#p27032. Because of that, keywords and string values in error messages in solver log file is written in lowercase.

_File_ values are used to specify file or directory, and maintain their letter case when the value is double-quoted. If _File_ values are specified without double-quotation marks, they are also converted to lowercase by ElmerSolver. For example, `Simulation :: Post File = Case.SIF` saves the simulation result in _case.sif_ while `Simulation :: Post File = "Case.SIF"` saves the simulation result in _Case.SIF_. (This tricky behavior may cause problems in OSs where file path is case-sensitive.)

## Double quotation marks

_String_ values are typically double-quoted in SIF, but they work without the double quotation marks. For example, `Simulation Type = "Steady State"` can be replaced with `Simulation Type = Steady State`. 
_File_ values are also typically double-quoted in SIF. If _File_ values are specified without double-quotation marks, they are converted to lowercase by ElmerSolver as described above.

On the other hand, MATC expressions always have to be double-quoted like:
```
Density = Variable Temperature
  MATC "1000*(1-1.0e-4*(tx-273))"
```

## In-line style
As explained in ElmerSolver Manual, keyword commands can be written with in-line style. For example, writing a line `Body Force 1 :: Heat Source = 1.0` out of sections is equal to writing `Heat Source = 1.0` inside `Body Force 1` section. There are some exception in keyword commands of Header section. For more details, please check [Header section](./Header-section).


