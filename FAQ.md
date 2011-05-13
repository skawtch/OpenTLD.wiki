# FAQ - Frequently Asked Questions

* **I have trouble installing/running, what should I do?**

Check in the [[Installation]] wiki page if you find relevant information. Then, search in the [OpenTLD google group](https://groups.google.com/forum/#!forum/opentld) for your problem. **Only** if you don't find a relevant discussion, open a new thread there, and add the problem and solution to the Wiki here on github (it is editable by everybody for now).

* **lk.cpp [...] error: cv.h: No such file or directory**

Either you have not installed the header files of openCV (Ubuntu: Package libcv-dev), or something is wrong with your library paths.

* **What's up with the Octave branch?**

The octave branch is intended to offer people who don't/can't use Matlab an open-source alternative by using the Matlab replacement [Octave](http://www.gnu.org/software/octave/). 
This version is not official for now, and lives in a branch separate from the [official one](https://github.com/zk00006/OpenTLD/). 
The branch intends to maintain complete Matlab compatibility for easy comparison. 
For now, the most advanced version can probably be found [here](https://github.com/bilderbuchi/OpenTLD), but check the [commit network](https://github.com/bilderbuchi/OpenTLD/network) if there have been other developments.

As of April 27th, the Octave code is executing/running, but the code [does not track correctly](https://github.com/zk00006/OpenTLD/issues/9). Effort is needed to find the remaining bugs.

* **[octave] Warning: unable to find mkoctfile in expected location:**

mkoctfile is missing. Normally, it is part of the octave-headers package.