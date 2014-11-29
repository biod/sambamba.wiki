For compilation you need either DMD compiler (install from repository of download from http://dlang.org/download.html) or LDC (https://github.com/ldc-developers/ldc)

You can either build executables separately (see Makefile goals), or build a single executable `sambamba`

## Documentation

HTML versions of man pages are available for all tools:

* [sambamba view](https://github.com/lomereiter/sambamba/wiki/%5Bsambamba-view%5D-documentation)
* [sambamba index](https://github.com/lomereiter/sambamba/wiki/%5Bsambamba-index%5D-documentation)
* [sambamba sort](https://github.com/lomereiter/sambamba/wiki/%5Bsambamba-sort%5D-documentation)
* [sambamba merge](https://github.com/lomereiter/sambamba/wiki/%5Bsambamba-merge%5D-documentation)
* [sambamba pileup](https://github.com/lomereiter/sambamba/wiki/%5Bsambamba-pileup%5D-documentation)
* [sambamba slice](https://github.com/lomereiter/sambamba/wiki/%5Bsambamba-slice%5D-documentation)
* [sambamba flagstat](https://github.com/lomereiter/sambamba/wiki/%5Bsambamba-flagstat%5D-documentation)

## How to compile

    make

The executable <code>sambamba</code> will be in <code>build/</code> directory. You can just copy it to <code>/usr/local/bin</code> or add the directory to <code>PATH</code>.

In order to compile with optimizations, use LDC compiler and <code>sambamba-ldmd2-64</code> make target. Note that the resulting sambamba binary will be smaller and much faster then the dmd compiled version.