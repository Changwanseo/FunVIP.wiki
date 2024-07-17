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
