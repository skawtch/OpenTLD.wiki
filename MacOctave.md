# Installing Octave for OpenTLD on Mac

We can install everything as either 32-bit. Or as 64-bit. But not a mixture of both. I tried both and ended up with 64-bit homebrew. Since for me, homebrew failed to compile octave as 32-bit only (despite applying the `--build32` flag). For that reason its suggested to try the 64-bit homebrew compilation first of all.

A faster way to install Octave on the Mac is to download the official binary. However the pre-built `Octave.app` may contain both 32-bit and `x86_64` binaries. Therefore OS X will run `octave` as `x86_64` before attempting to load associated dependencies. Similarly this may break OpenTLD if pointing to 32-bit binaries (OpenCV, GNU Fortran). Another drawback of `Octave.app` is that being in a self-contained bundle, the system paths / library paths and configuration don't seem to work as well as for the homebrew version.

## 64-bit

  * `brew install graphicsmagick --with-magick-plus-plus && brew install fltk --HEAD && brew install octave`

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

Usually its architecture mismatch. A mixture of 32-bit and 64-bit libraries

    ld: warning: in /Applications/Octave.app/Contents/Resources/bin/octave-3.4.0, file was built for i386 which is not the architecture being linked (x86_64)
    ld: warning: in /Applications/Octave.app/Contents/Resources/lib/octave-3.4.0/liboctinterp.dylib, file was built for i386 which is not the architecture being linked (x86_64)
    ld: warning: in /Applications/Octave.app/Contents/Resources/lib/octave-3.4.0/liboctave.dylib, file was built for i386 which is not the architecture being linked (x86_64)
    ld: warning: in /Applications/Octave.app/Contents/Resources/lib/octave-3.4.0/libcruft.dylib, file was built for i386 which is not the architecture being linked (x86_64)
    ld: warning: in /Applications/Octave.app/Contents/Resources/lib/libfftw3f.a, file was built for unsupported file format which is not the architecture being linked (x86_64)
    ld: warning: in /usr/local/lib/libgfortranbegin.a, file was built for unsupported file format which is not the architecture being linked (x86_64)
    ld: warning: in /usr/local/lib/libgfortran.a, file was built for unsupported file format which is not the architecture being linked (x86_64)
    ld: warning: in /usr/lib/gcc/i686-apple-darwin10/4.2.1/libgcc.a, file was built for unsupported file format which is not the architecture being linked (x86_64)

Since the required library cant be loaded (architecture mismatch). Then subsequent `undefined symbol` errors may obscure the first error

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

When such mismatch occurs then its usually easier to recompile just the dependant libraries rather than Octave itself. Ie swap over the openCV or GNU Fortran as necessary.

Run `octave --version` to check the architecture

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

## Octave.app

  * Download [Octave.app](http://sourceforge.net/projects/octave/files/Octave%20MacOSX%20Binary) from [Sourceforge](http://octave.sourceforge.net/)

    * `ln -sf /Applications/Octave.app/Contents/Resources/bin/octave ~/bin/`

    * This is assuming that `~/bin` is on your `$PATH`.

    * Only link directly to the `octave` binary. NEVER add `.../Resources/bin/` to your `$PATH`.
