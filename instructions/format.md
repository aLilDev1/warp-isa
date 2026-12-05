The *instruction* directory of this repository is structured as stated.  
This file may be changed, but those changes would only apply to new or changed codes.  
  
*Category name and hexadecimal code byte* as directory,  
&emsp; *Section name and hexadecimal code byte* as directory, with files listed below inside if directly linked to instruction.  
&emsp;&emsp; *Mnemonic of instruction, and hexadecimal code byte* as directory, with files listed below inside.  
  
*notes.md*, includes more notes about a specific code.  
  
Instructions directories usually includes:
| ***File name***   | ***Required?*** | ***Description***                                                                                    | 
|-------------------|-----------------|------------------------------------------------------------------------------------------------------|
| *syntax.md*       | *Yes*           | Describes usual compiler syntax, or at least official compiler syntax.                               |
| *compilation.md*  | *Yes*           | States how the instruction is compiled                                                               |
| *requirements.md* | *No*            | Processor requirements for this instruction, may also be present in category or section directories. |
| *description.md*  | *Yes*           | Describes what the processor does to execute the instruction, may include descriptions in ANSI-C.    |
| *notes.md"        | *No*            | Notes, self explanatory.                                                                             |