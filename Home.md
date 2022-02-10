
Sometimes, we will do repeatedly something, and could do by codes. To improve efficiency, we could encapsulation codes to a button in MATLAB. The shortcut buttons show fellow:
![shortcut](https://github.com/LLiang-Li/MATLAB_SHORTKEY/blob/main/Image/shortcut.png) 
Now, There are some shortcuts who are:
[new_model](https://github.com/LLiang-Li/MATLAB_SHORTKEY/blob/main/new_model.m), 

# [new_model](https://github.com/LLiang-Li/MATLAB_SHORTKEY/blob/main/new_model.m)
During MBD(Model Based Design), we create a blank model and need to configurate it to proper model setting. The configuration will waste litte, and let's dislike. The shortcut script will help us solve it. The script will create a simulink model with fixed-step solver, ert.tlc, code report and not data record. Generally, the script will create a blank model as fellow:
![new_model](https://github.com/LLiang-Li/MATLAB_SHORTKEY/blob/main/Image/new_model.png)

# [regenerate_code](https://github.com/LLiang-Li/MATLAB_SHORTKEY/blob/main/regenerate_code.m)
Sometimes, when we modify TLC but don't change simulink any blocks, the code generation will regenerate c code. If we want to solve it, wo should delete slprj, build folder and mode_name.slxp, or the code will show last result. The script will delete file and folders. Generally, the result of script is show as fellow:
`***************************************************************************************************
*                                                                                                 *
*                                     Code Generate                                               *
*                                                                                                 *
***************************************************************************************************
***************************************************************************************************
Delete the temp file of the model!
***************************************************************************************************
Model Name:   untitled
***************************************************************************************************
Start code genration
### Starting build procedure for: untitled
### Generating code and artifacts to 'Model specific' folder structure
### Generating code into build folder: C:\Users\Administrator\Documents\MATLAB\files\model\My_file\untitled_ert_rtw
### Invoking Target Language Compiler on untitled.rtw
### Using System Target File: C:\Program Files\Polyspace\R2021a\rtw\c\ert\ert.tlc
### Loading TLC function libraries
......
### Initial pass through model to cache user defined code
.
### Caching model source code
........................
    ### Writing header file untitled_types.h
    ### Writing header file untitled.h
    ### Writing header file rtwtypes.h
    ### Writing source file untitled.c
    ### Writing header file untitled_private.h
.
    ### Writing source file ert_main.c
  ### TLC code generation complete.
### Creating HTML report file untitled_codegen_rpt.html
### Using toolchain: MinGW64 | gmake (64-bit Windows)
### Creating 'C:\Users\Administrator\Documents\MATLAB\files\model\My_file\untitled_ert_rtw\untitled.mk' ...
### Successful completion of code generation for: untitled
### Simulink cache artifacts for 'untitled' were created in 'C:\Users\Administrator\Documents\MATLAB\files\model\My_file\untitled.slxc'.

Build Summary

Top model targets built:

Model     Action          Rebuild Reason                                    
============================================================================
untitled  Code generated  Code generation information file does not exist.  

1 of 1 models built (0 models already up to date)
Build duration: 0h 0m 3.067s
***************************************************************************************************
Completed!
***************************************************************************************************`
