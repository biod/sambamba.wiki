Some command line tools built on top of the library are located in <code>CLItools/</code> directory. For compilation you need either DMD compiler (install from repository of download from http://dlang.org/download.html) or GDC (install according to instructions on https://bitbucket.org/goshawk/gdc/wiki/Home)

Here is a brief description of what is available.

## bam-fetch

    Usage: ./build/bam-fetch [options] <input.bam> region1 [...]
    
    Options: -q, --quality-threshold=THRESHOLD
                        skip reads with mapping quality less than THRESHOLD
             -r, --read-group=READGROUP
                        output only reads from read group READGROUP

Regions are specified as in samtools, e.g. "chr1:1,000-2000" or "chr2" or "chr3:1,000,000".
The tool outputs reads in SAM format.

### How to compile

    cd CLItools/
    make bam-fetch-dmd

The executable <code>bam-fetch</code> will be in <code>CLItools/build</code> directory.