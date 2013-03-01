# For MSB-A2

## Prerequisites

On a Debian based system the following packets have to be installed:
* build-essential
* libgmp3-dev
* libmpfr-dev
* libmpc-dev
* libc6-dev-i386
* libc6-dev-amd64
* zip

e.g.
<pre>
aptitude install build-essential libgmp3-dev libmpfr-dev libmpc-dev libc6-dev-i386 libc6-dev-amd64 zip
</pre>

## Toolchain build script

In your local copy of the RIOT repository you'll find a subdirectory `dist/tools/toolchains`. This directory contains a script called `build_gnuarm.sh`. To build the entire toolchain call this script with `build_all`:
<pre>
./tools/toolchains/build_gnuarm.sh build_all
</pre>