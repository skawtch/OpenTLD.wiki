# Installing Octave for OpenTLD on Mac

The fastest and easiest way to install Octave on the Mac is to download the official binary. However the pre-built `Octave.app` Universal Binary also contains `x86_64` build. Therefore OS X will will run `octave` as `x86_64` by default. Perhaps this breaks OpenTLD when linking to 32-bit binaries (OpenCV, GNU Fortran).

* Install Octave by 1 of 2 ways:

We can install everything as either 32-bit. Or as 64-bit. But not a mixture of both. I tried both ways - for me only 64-bit worked since homebrew couldn't seem to compile octave 32-bit only despite applying the `--build32` flag. So for that reason its suggested to try the 64-bit compilation first of all.

## 64-bit

  * `brew install graphicsmagick --with-magick-plus-plus && brew install fltk --HEAD && brew install octave`

  * Or download [Octave.app](http://sourceforge.net/projects/octave/files/Octave%20MacOSX%20Binary) from [Sourceforge](http://octave.sourceforge.net/)

    * `ln -sf /Applications/Octave.app/Contents/Resources/bin/octave ~/bin/`

      * This is assuming that `~/bin` is on your `$PATH`.

      * Only link directly to the `octave` binary. NEVER add `.../Resources/bin/` to your `$PATH`.

* Download the Octave packages we need for OpenTLD. Latest versions are at [[http://octave.sourceforge.net/packages.php]].

  * [miscellaneous](http://sourceforge.net/projects/octave/files/miscellaneous-1.0.11.tar.gz)

  * [statistics](http://sourceforge.net/projects/octave/files/statistics-1.0.10.tar.gz)

  * [image](http://sourceforge.net/projects/octave/files/image-1.0.14.tar.gz)

* Misc ^^ depends on GNU Fortran so install it. Currently Mac homebrew won't install `libgfortran` to your default library path (even with `brew link`). So we also must create links to `libgfortran` in `/usr/local/lib`. Notice that the `x86_64/` part of the path isn't required for 32-bit.

  * `brew install gfortran --build32`

  * `brew link gfortran --build32`

  * `ln -sf /usr/local/lib/gcc/i686-apple-darwin10/4.2.1/x86_64/libgfortran.a /usr/local/lib`

  * `ln -sf /usr/local/lib/gcc/i686-apple-darwin10/4.2.1/x86_64/libgfortranbegin.a /usr/local/lib`

  * `ln -sf /usr/local/lib/gcc/i686-apple-darwin10/4.2.1/x86_64/libgfortranbegin.so /usr/local/lib`

* Now install the octave packages with octave
  
  * `echo pkg install miscellaneous-1.0.11.tar.gz | octave`

  * `echo pkg install statistics-1.0.10.tar.gz | octave`

  * `echo pkg install image-1.0.14.tar.gz | octave`


## 32-bit

Its necessary to install octave with `brew install octave --build32`. Having to compile Octave in its entirety is also a longer process.

  * `brew install graphicsmagick --with-magick-plus-plus && brew install fltk --HEAD && brew install octave --build32`

* Download the Octave packages we need for OpenTLD. Latest versions are at [[http://octave.sourceforge.net/packages.php]].

  * [miscellaneous](http://sourceforge.net/projects/octave/files/miscellaneous-1.0.11.tar.gz)

  * [statistics](http://sourceforge.net/projects/octave/files/statistics-1.0.10.tar.gz)

  * [image](http://sourceforge.net/projects/octave/files/image-1.0.14.tar.gz)

* Misc ^^ depends on GNU Fortran so install it. Currently Mac homebrew won't install `libgfortran` to your default library path (even with `brew link`). So we also must create links to `libgfortran` in `/usr/local/lib`. 64-bit Note: To build the 64-bit libs (without `--build32`) then link instead to inside the `/x86_64` subdirectory of `/usr/local/lib/gcc/i686-apple-darwin10/4.2.1`.

  * `brew install gfortran --build32`

  * `brew link gfortran --build32`

  * `ln -s /usr/local/lib/gcc/i686-apple-darwin10/4.2.1/libgfortran.a /usr/local/lib`

  * `ln -s /usr/local/lib/gcc/i686-apple-darwin10/4.2.1/libgfortranbegin.a /usr/local/lib`

  * `ln -s /usr/local/lib/gcc/i686-apple-darwin10/4.2.1/libgfortranbegin.la /usr/local/lib`

* Now install the octave packages with octave
  
  * `echo pkg install miscellaneous-1.0.11.tar.gz | octave`

  * `echo pkg install statistics-1.0.10.tar.gz | octave`

  * `echo pkg install image-1.0.14.tar.gz | octave`

## Possible errors

You will encounter these errors if there is a mixture of 32-bit and 64-bit libraries

    ld: warning: in /Applications/Octave.app/Contents/Resources/bin/octave-3.4.0, file was built for i386 which is not the architecture being linked (x86_64)
    ld: warning: in /Applications/Octave.app/Contents/Resources/lib/octave-3.4.0/liboctinterp.dylib, file was built for i386 which is not the architecture being linked (x86_64)
    ld: warning: in /Applications/Octave.app/Contents/Resources/lib/octave-3.4.0/liboctave.dylib, file was built for i386 which is not the architecture being linked (x86_64)
    ld: warning: in /Applications/Octave.app/Contents/Resources/lib/octave-3.4.0/libcruft.dylib, file was built for i386 which is not the architecture being linked (x86_64)
    ld: warning: in /Applications/Octave.app/Contents/Resources/lib/libfftw3f.a, file was built for unsupported file format which is not the architecture being linked (x86_64)
    ld: warning: in /usr/local/lib/libgfortranbegin.a, file was built for unsupported file format which is not the architecture being linked (x86_64)
    ld: warning: in /usr/local/lib/libgfortran.a, file was built for unsupported file format which is not the architecture being linked (x86_64)
    ld: warning: in /usr/lib/gcc/i686-apple-darwin10/4.2.1/libgcc.a, file was built for unsupported file format which is not the architecture being linked (x86_64)

And if a required library cannot be loaded (since its the wrong architecture) then many undefined symbols may obscure the first error

    Undefined symbols:
      "_mxGetM", referenced from:
          _mexFunction in distance.o
          _mexFunction in distance.o
      "_mxGetN", referenced from:
          _mexFunction in distance.o
          _mexFunction in distance.o
      "_mexPrintf", referenced from:
          _mexFunction in distance.o
          _mexFunction in distance.o
          _mexFunction in distance.o
          _mexFunction in distance.o
      "_mxCreateDoubleMatrix", referenced from:
          _mexFunction in distance.o
      "_mxGetPr", referenced from:
          _mexFunction in distance.o
          _mexFunction in distance.o
          _mexFunction in distance.o
          _mexFunction in distance.o
    ld: symbol(s) not found
    collect2: ld returned 1 exit status

When such mismatch occurs then its usually easier to just recompile the dependant libraries rather than Octave itself. Ie swap over the openCV or GNU Fortran as necessary.

Run `octave --version` to check the architecture for which it was built:

    janitors-Mac-mini:predator id$ octave --version
    GNU Octave, version 3.4.0
    Copyright (C) 2011 John W. Eaton and others.
    This is free software; see the source code for copying conditions.
    There is ABSOLUTELY NO WARRANTY; not even for MERCHANTABILITY or
    FITNESS FOR A PARTICULAR PURPOSE.
    
    Octave was configured for "x86_64-apple-darwin10.6.0".
    
    Additional information about Octave is available at http://www.octave.org.
    
    Please contribute if you find this software useful.
    For more information, visit http://www.octave.org/help-wanted.html
    
    Read http://www.octave.org/bugs.html to learn how to submit bug reports.
