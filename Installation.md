The following sections will contain brief tutorials on the installation process on different OSs and notes on common installation issues across platforms. Version information for successful installations will also be noted as it becomes available.
## Windows
Tested on: Matlab R2010a, VS2010, Windows 7 (32-bit, 64-bit), OpenCV2.2
1.1 Install OpenCV
    a) make sure to compile opencv 
    b) make sure that system variable PATH includes the directory to the OpenCV DLLs 
1.2 Check paths in 'compile.m' file
1.3 run 'compile.m', if you get errors go to OpenTLD discussion group
1.4 run 'run_TLD.m', TLD should track a motorbike
(Taken from the master repository's README in commit 4649a5d93438b22f1891 on 14 April 2011.
## Mac
Installation on MacOS works, but there is not a tutorial at this time.
## Linux
Installation on Linux works, but there is not a tutorial at this time.
## Common Issues when Compiling
* The tilde character ~ is used in some of the Matlab code as a dummy variable. Older versions of Matlab do not support this notation, though, so you may need to replace these characters with your own (arbitrary) variable names.

This page is based in part on conversations on the OpenTLD discussion group at: [[http://groups.google.com/group/opentld/]]