#### Questions for FunVIP
Q. I have questions or found errors to report. Where can I report them?  
A. Use [Issues tab](https://github.com/Changwanseo/FunVIP/issues) or send me an email. If your questions are important, or can be easily occured, it will be added to this FAQ session

#### FAQ for FunVIP installation on Windows
Q. Error starting with "error : Microsoft Visual C++ 14.0 is required" has occured  
~~A. You might have missed installing visual c++, which is required for python 3.9+ system. Click [here](https://visualstudio.microsoft.com/visual-cpp-build-tools/) to install~~

A. (2024. 07. 11 update) Use FunVIP version equal or higher than 0.3.23.3

Q. Error "error : Microsoft Visual C++ 14.0 is required" is occuring even after installing visual c++  
~~A. This usually happens when you initially fails installing visual c++ build tool, and trying again. The main causes are cached FunVIP setup files do not update visual c++ build tool has been installed. Use
``` pip cache purge ``` to remove cache, and try installing again.~~

A. (2024. 07. 11 update) Use FunVIP version equal or higher than 0.3.23.3


#### FAQ for FunVIP installation on Mac
Q. Is there any plans to support Apple Silicon Mac in native mode?  
A. There are so many dependencies correlated to FunVIP installation. We are waiting for all dependencies being solved. 


#### FAQ for FunVIP errors on Linux
Q. I've got this qt error. What should I do?
```
qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "" even though it was found.
This application failed to start because no Qt platform plugin could be initialized. Reinstalling the application may fix this problem.

Available platform plugins are: eglfs, linuxfb, minimal, minimalegl, offscreen, vnc, wayland-egl, wayland, wayland-xcomposite-egl, wayland-xcomposite-glx, webgl, xcb.
```
A. This is a temporary solution and requires sudo. We're currently looking for other solution
```
sudo apt update
sudo apt install qt5-default libxcb-xinerama0-dev
```
#### Some gene trees are missing
First, see {RUNNAME}/05_Alignment/failed directory
If your alignment is there, it means that there exists sequence with non-overlapping regions, like this
![image](https://github.com/user-attachments/assets/ece470eb-46ca-405e-b14c-5492f429be20)

If so, remove the sequence with unmatching regions, so that at least one column should be overlapping over alignment

If you are using Geneious, you can easily detect with right click -> sort -> By Alignment length

![image](https://github.com/user-attachments/assets/5fc7a05a-1810-436d-a63b-360276363ef0)
![image](https://github.com/user-attachments/assets/3efef765-0e7f-4e63-9c44-648d2c58f13d)


