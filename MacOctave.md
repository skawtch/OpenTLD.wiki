Installing Octave on Mac (for OpenTLD)

Its simplest to use the official pre-packaged OS-X binary. You can also install octave with `brew install octave`. However compiling takes longer since octave has many dependencies.

* Install [Octave.app](http://sourceforge.net/projects/octave/files/Octave%20MacOSX%20Binary) available from [Octave on Sourceforge](http://octave.sourceforge.net/)

* `ln -sf /Applications/Octave.app/Contents/Resources/bin/octave ~/bin/`

  * This is assuming that `~/bin` is on your `$PATH`.

  * Only link directly to the `octave` binary. NEVER add `.../Resources/bin/` to your `$PATH`.

* Download the Octave packages we need for OpenTLD. Latest versions are at [[http://octave.sourceforge.net/packages.php]].

  * [miscellaneous](http://sourceforge.net/projects/octave/files/miscellaneous-1.0.11.tar.gz)

  * [statistics](http://sourceforge.net/projects/octave/files/statistics-1.0.10.tar.gz)

  * [image](http://sourceforge.net/projects/octave/files/image-1.0.14.tar.gz)

* Install dependencies for the above ^^ octave packages.

  * `brew install gfortran`

* Now install the octave packages with octave
  
  * `echo pkg install miscellaneous-1.0.11.tar.gz | octave`

  * `echo pkg install statistics-1.0.10.tar.gz | octave`

  * `echo pkg install image-1.0.14.tar.gz | octave`
