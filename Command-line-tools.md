There are several command line tools, located in <code>CLItools/</code> directory. For compilation you need either DMD compiler (install from repository of download from http://dlang.org/download.html) or GDC (install according to instructions on https://bitbucket.org/goshawk/gdc/wiki/Home)

You can either build executables separately (see Makefile goals), or build a single executable `sambamba`

## Documentation

HTML versions of man pages are available for all tools:

* [sambamba view](https://github.com/lomereiter/sambamba/wiki/%5Bsambamba-view%5D-documentation)
* [sambamba index](https://github.com/lomereiter/sambamba/wiki/%5Bsambamba-index%5D-documentation)
* [sambamba sort](https://github.com/lomereiter/sambamba/wiki/%5Bsambamba-sort%5D-documentation)
* [sambamba merge](https://github.com/lomereiter/sambamba/wiki/%5Bsambamba-merge%5D-documentation)
* [sambamba flagstat](https://github.com/lomereiter/sambamba/wiki/%5Bsambamba-flagstat%5D-documentation)

## How to compile

    cd CLItools/
    make sambamba-dmd

The executable <code>sambamba</code> will be in <code>CLItools/build</code> directory. You can just copy it to <code>/usr/local/bin</code>.