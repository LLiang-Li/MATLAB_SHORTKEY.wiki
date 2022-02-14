
Sometimes, we will do repeatedly something, and could do by codes. To improve efficiency, we could encapsulation codes to a button in MATLAB. The shortcut buttons show fellow:
![shortcut](https://github.com/LLiang-Li/MATLAB_SHORTKEY/blob/main/Image/shortcut.png) 
Now, There are some shortcuts who are:
[new_model](https://github.com/LLiang-Li/MATLAB_SHORTKEY/blob/main/new_model.m), [regenerate_code](https://github.com/LLiang-Li/MATLAB_SHORTKEY/blob/main/regenerate_code.m)

# [new_model](https://github.com/LLiang-Li/MATLAB_SHORTKEY/blob/main/new_model.m)
During MBD(Model Based Design), we create a blank model and need to configurate it to proper model setting. The configuration will waste litte, and let's dislike. The shortcut script will help us solve it. The script will create a simulink model with fixed-step solver, ert.tlc, code report and not data record. Generally, the script will create a blank model as fellow:
![new_model](https://github.com/LLiang-Li/MATLAB_SHORTKEY/blob/main/Image/new_model.png)

# [regenerate_code](https://github.com/LLiang-Li/MATLAB_SHORTKEY/blob/main/regenerate_code.m)
Sometimes, when we modify TLC but don't change simulink any blocks, the code generation will regenerate c code. If we want to solve it, wo should delete slprj, build folder and mode_name.slxp, or the code will show last result. The script will delete file and folders. Generally, the result of script is show as fellow:
![regenerate_code](https://github.com/LLiang-Li/MATLAB_SHORTKEY/blob/main/Image/regenerate_code.png)