# C-PAC's task
Functional magnetic resonance imaging, or [functional MRI](https://en.wikipedia.org/wiki/Functional_magnetic_resonance_imaging#:~:text=Functional%20magnetic%20resonance%20imaging%20or,to%20that%20region%20also%20increases.) (fMRI) measures brain activity by detecting changes associated with blood flow. The goal of fMRI data analysis is to detect correlations between brain activation and a task the subject performs during the scan.

In order to analyze fMRI scans more efficiently, These scan data need to be pre-processed. An example of fMRI scan preprocess can be found at [fMRI Tutorial #4: Preprocessing](https://andysbrainbook.readthedocs.io/en/latest/fMRI_Short_Course/fMRI_04_Preprocessing.html).

C-PAC (the Configurable Pipeline for the Analysis of Connectomes) is a software package for fMRI data preprocessing. It is designed to pre-process fMRI scan data with various configurable preprocess options. 

# What's C-PAC_GUI doing?
![](https://github.com/radiome-lab/C-PAC_GUI/blob/feature/progress-tracking/wikiImage/c-pac.jpg) _The C-PAC project structure: C-PAC dashboard and C-PAC clusters (TACC and AWS clusters, in this case). The above image comes from Yiran Su and belongs to the public domain._ 

C-PAC tasks are executed on calculation cluster containers, as shown in the above figure. The C-PAC_GUI (dashboard) is designed to communicate with C-PAC clusters, by configuring C-PAC running parameters and submitting the execution instructions to these clusters, as well as presenting the clusters’ processing results. To be more detailed, the dashboard will communicate with the web backend API of C-PAC clusters. Once receiving instructions from the dashboard, the cluster's schedulers will schedule pre-processing jobs for the C-PAC computing containers. 

# Tech stack of C-PAC_GUI
C-PAC_GUI (dashboard) is written in React.js. 2 React libraries: React-Redux and Redux-Saga are applied for global state updates and asynchronized operations. 