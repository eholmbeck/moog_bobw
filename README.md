# MOOG Best of Both Worlds

This version combines the updates from Alex Ji's [MOOG with scatterinig](https://github.com/alexji/moog17scat), but with the Supermongo (SM) capabilities back in.
Shamelessly combined using Claude.

This version has been tested on Apple M1 Max with arm64.

## Install

 1. As with the original MOOG, edit the `moogpath` in Moog.f to point to this directory on your local machine.

 2. Edit the X11LIB and SMLIB variables in Makefile.xxx.

 3. Finally, run `make -f Makefile.xxx`. This should produce the `MOOG` (or `MOOGSILENT`) executable.

 4. Add `MOOG` to your path or sym-link to /usr/local/bin.


