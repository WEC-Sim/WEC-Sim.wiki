# Applications

In this section, we describes how to use WEC-Sim to model two different WECs.  The first application models a two-body point absorber WEC and the second application models an OSWEC.

## 1 - Reference Model 3 Two-Body Point Absorber

### 1.1 - Geometry Definition
As the first application of the WEC-Sim code, We selected the Reference Model 3 (RM3) two-body point absorber design. Although the WEC is free to move in all 6DOF in response to wave motion, power is captured in the relative heave direction. The RM3 device was selected only  because the design has already been well characterized both numerically and experimentally as a result of the DOE-funded Reference Model Project, more information on this project available at [http://energy.sandia.gov/rmp](http://energy.sandia.gov/rm). In addition, the device has relatively simple operating principles and is representative of what WEC industry is currently pursuing. RM3 is a simple two-body point absorber, consisting of a float and a reaction plate. The full-scale dimensions of the RM3 are shown in Figure \ref{RM3_Geom}, and the mass properties are defined in Table \ref{RM3_MassProps}.


![](https://github.com/WEC-Sim/WEC-Sim/blob/dev/documentation/wiki_images/Applications/RM3_Geom.jpg)

![](https://github.com/WEC-Sim/WEC-Sim/blob/dev/documentation/wiki_images/Applications/RM3_MassProps.jpg)

## 1.2 - Modeling RM3 in WEC-Sim
In this section,  we provide a step by step tutorial on how to set up and run the RM3 simulation in WEC-Sim. We have also created a supplemental RM3 WEC-Sim Tutorial Video to demonstrate how to set up and run the RM3 simulation in WEC-Sim. The tutorial video is included in the WEC-Sim code download package under the documentation folder. 

As described in \hyperlink{chapter.3}{Chapter 3}, all WEC-Sim models consist of a input file (\texttt{wecSimInputFile.m}), and a Simulink model file (\texttt{RM3.slx}). To run the WEC-Sim simulation, the user needs to provide results from the WAMIT, frequency-domain BEM solver, to populate the WEC-Sim hydrodynamic coefficients. The WAMIT hydrodynamic results were pregenerated. The WAMIT output file corresponds to the \texttt{buoywamit.out} file, contained in the wamit subfolder. Note that all the hydrodynamic coefficients MUST be output at the center of gravity. In addition, the user needs to specify the 3-D geometry file in the form of a \texttt{<STL file name>.stl} file with the origin of the coordinate system at the center of gravity for the WEC-Sim visualizations. For the RM3 run consisting of a buoy and a spar plate, these files correspond to the \texttt{float.stl} and \texttt{plate.stl} files, respectively, which are located in the geometry subfolder.

\textbf{\textit{RM3 Simulink Model File}}\\
The first step to initiate a WEC-Sim simulation is to create the Simulink model file by dragging and dropping blocks from the WEC-Sim library into the \texttt{<WEC model name>.slx} file (see \hyperlink{chapter.4}{Chapter 4} for more details). 

\textbf{Step 1:} Place two \texttt{Rigid Body} blocks from the WEC-Sim library in the Simulink model file, one for each RM3 rigid body, as shown in Figure \ref{RM3_WECSim_Body2}. 

\textbf{Step 2:} Double click on the \texttt{Rigid Body} block, and rename the instances of the body. The first body should be titled \texttt{body(1)}, and the second body should be titled \texttt{body(2)}. Additional properties of these body blocks are defined in the following RM3 MATLAB Input File section (Section~\ref{InputFile}). 

![](https://github.com/WEC-Sim/WEC-Sim/blob/dev/documentation/wiki_images/Applications/RM3_WECSim_Body.jpg)


\textbf{Step 3:} Place the \texttt{Global Reference Frame} from the WEC-Sim library in the Simulink model file, as shown in Figure \ref{RM3_WECSim_SeaFloor}. The global reference frame acts as the seabed to which all other bodies are linked through joints or constraints.

![](https://github.com/WEC-Sim/WEC-Sim/blob/dev/documentation/wiki_images/Applications/RM3_WECSim_GlobalRef.jpg)

\textbf{Step 4:} Use the \texttt{Floating} constraint block to connect the plate to the seabed. This is done because the RM3 is free to move in all 6 DOF relative to the global reference frame. Step 4 and 5 connections are shown in Figure \ref{RM3_WECSim}. 

![](https://github.com/WEC-Sim/WEC-Sim/blob/dev/documentation/wiki_images/Applications/RM3_WECSim.jpg)

textbf{Step 5:} Place a \texttt{Translational PTO (Local Z)} PTO block to connect the float to the spar. This is necessary because the float is restricted to heave motion relative to the plate. For the RM3 simulation, the translational PTO block is used to model the WEC's PTO as a linear damper. The parameters are defined in the RM3 MATLAB Input File section (Section~\ref{InputFile}). \\

When setting up a WEC-Sim model, it is important to note the base and follower frames. For example, for the constraint between the plate and the seabed, the seabed should be defined as the base because it is the Global Reference Frame.  Similarly, for the PTO between the float and the plate, the plate should be defined as the base.\\

\textbf{\textit{RM3 MATLAB Input File}}\label{InputFile}\\
In this section, we define the WEC-Sim MATLAB input file for the RM3 model. Each of the lines are commented to explain the purpose of the defined parameters. For the RM3 model, the user must define the simulation parameters, body properties, PTO, and constraint definitions. The specified input parameters for RM3 are shown in Figure \ref{fig:RM3inputFile}. \\

![](https://github.com/WEC-Sim/WEC-Sim/blob/dev/documentation/wiki_images/Applications/RM3wecSimInputFile.m)

\textbf{\textit{RM3 WEC-Sim Model}}\\
Once the WEC-Sim Simulink model is set up and the RM3 properties are defined in the MATLAB input file, the user can then run the RM3 model in WEC-Sim.  Figure \ref{RM3_WECSim_GUI} shows the final RM3 Simulink model and the WEC-Sim GUI during the simulation. For more information on using WEC-Sim to model the RM3 device, refer to \cite{kelley_ruehl_preliminary_2014} and \cite{y._yu_development_2014}.

![](https://github.com/WEC-Sim/WEC-Sim/blob/dev/documentation/wiki_images/Applications/RM3_WECSim_GUI.jpg)