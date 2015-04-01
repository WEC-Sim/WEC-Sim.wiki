=Getting Started=
WEC-Sim is implemented in [http://www.mathworks.com/products/matlab/ MATLAB] and running the code requires that you install MATLAB, the MATLAB toolboxes presented in the Table below, and the WEC-Sim source code. WEC-Sim was developed in MATLAB R2014a and we recommend using this MATLAB version.

{| class="wikitable"
|+MATLAB software required to run WEC-Sim.
|-
! Matlab Package
! Recommended Version
|-
| MATLAB
| R2014a Version 8.3
|-
| Simulink
| R2014a Version 8.3
|-
| SimMechanics
| R2014a Version 4.4
|-
| Simscape
| R2014a Version 3.11
|}

==Downloading and Installing WEC-Sim==
===Step 1: Install MATLAB===
Download and install MATLAB and the MATLAB toolboxes presented in the previous section. Ensure you have the required toolboxes installed by running the <code>ver</code> command from the [http://www.mathworks.com/help/matlab/matlab_env/enter-statements-in-command-window.html MATLAB Command Window]. Consult the [http://www.mathworks.com MathWorks website] for more information on performing this step.
===Step 2: Download WEC-Sim===
Download WEC-Sim from the [http://en.openei.org/wiki/WEC-Sim/ OpenEI website].
===Step 3: Add the WEC-Sim Source Code to the MATLAB Search Path===
Open the <code>wecSimStartup.m</code> file that is located in the functions folder within the WEC-Sim source code directory (referred to as <code>wecSimSource</code> in this document). Copy the code in the <code>wecSimStartup.m</code> le and past it into the startup.m le within the [http://www.mathworks.com/help/matlab/matlab_env/matlab-startup-folder.html MATLAB Startup Folder]. Set the <code>wecSimPath</code> variable to the location of the <code>wecSimSource</code> folder on your computer. Close MATLAB, restart the code, and then run the <code>path</code> command from the MATLAB
Command Window to verify that that the directories listed in <code>wecsim-path-setup.m</code> are in the [http://www.mathworks.com/help/matlab/search-path.html MATLAB Search Path].
===Step 4: Add the WEC-Sim Blocks to the Simulink Library Browser===
Open the Simulink Library Browser by typing <code>simulink</code> from the MATLAB Command Window. Once the Simulink Library Browser opens, select 'View'-->'Refresh Tree View'. At this point, you should be able to expand the WEC-Sim menu in the Libraries pane to view the WEC-Sim Body, Constraints, PTOs, and Frame blocks. The function of these blocks will be explained in XXXYYYZZ section. From now on every time you open Simulink in the WECSim Library Browser the WEC-Sim Body Elements, Constraints, PTOs, and Frames blocks will be available. For more help using and modifying library blocks refer to the [http://www.mathworks.com/help/simulink/ Simulink Documentation].
