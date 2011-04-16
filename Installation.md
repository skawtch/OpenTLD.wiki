### Windows

Tested on: Matlab R2010a, MS Visual Studio 2010, Windows 7 (32-bit, 64-bit), OpenCV2.2

1) Setup OpenCV

   a) compile OpenCV

   b) set system PATH variable to link to OpenCV DLLs

2) Setup mex compiler in Matlab 

   a) run: mex -setup

   b) select Visual Studio 2010 compiler from the list

3) Compilation of mex files

   a) check paths in 'compile.m' file

   b) run 'compile.m', if you get errors go to OpenTLD discussion group

4) run 'run_TLD.m', TLD should track a motorbike


## Mac
Installation on MacOS works, but there is not a tutorial at this time.

## Linux
1) Install OpenCV

	sudo apt-get install libcv-dev (this will most probably be 2.1)

2a) Install Matlab (>= R2009b). Possibly you will need some extension toolboxes (which?)

2b) There are efforts underway to make TLD work with Octave, an open source alternative to Matlab

	You will need to install octave >=3.4.

	Also, install octave extension packages miscellaneous, image, statistics from http://octave.sourceforge.net/packages.php

3) Check paths in 'compile.m' file

4) run 'compile.m', (either in matlab or octave). If you get errors go to OpenTLD discussion group

5) run 'run_TLD.m', TLD should track a motorbike

(Taken from the master in bilderduchi's fork, using the README in commit 33bef141d8d8ea87d9c0 on 15 April 2011.)

## Common Issues when Compiling
* The tilde character ~ is used in some of the Matlab code as a dummy variable. Older versions of Matlab do not support this notation, though, so you may need to replace these characters with your own (arbitrary) variable names.

## Alternatives to Matlab
There is an active group of people from the [Google Group](http://groups.google.com/group/opentld/) working toward an implementation using [Octave](http://www.gnu.org/software/octave/) instead of Matlab. Until development with Octave is stable, you will find the most recent updates of the Octave compatible code at https://github.com/bilderbuchi/OpenTLD/.

This page is based in part on conversations on the OpenTLD discussion group at: [[http://groups.google.com/group/opentld/]]