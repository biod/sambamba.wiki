## Installation

### Compiler

First, you need to install DMD compiler. (This tutorial doesn't touch GDC or LDC because they're a bit harder to get working.)

If you use Linux distribution, the compiler is likely to be in repositories. However, if it is missing or outdated, there're packages for Fedora, OpenSUSE, and Ubuntu on the official website: http://dlang.org/download.html

For Arch Linux, use 

```sh
    pacman -S dmd libphobos
```

Mac users can install DMD with <code>homebrew</code>:

```sh
    brew install dmd
```

Windows users can use the installer available at http://dlang.org/download.html (2nd and 3rd links).


Also, there is a DVM tool which has binaries for all common platforms and allows to install several versions of DMD [https://bitbucket.org/doob/dvm/wiki/Home](https://bitbucket.org/doob/dvm/wiki/Home) - much like RVM for Ruby.

### Library

```sh
    git clone https://github.com/lomereiter/BAMread.git
```

## First steps

There is a wonderful tool in DMD distribution, called rdmd. It will allow us to concentrate of writing scripts, not makefiles.

### Count reads

Let's start with very simple example, counting number of reads in BAM file.
For that, create a file <code>count.d</code> in root directory of the library
(for the sake of brevity, no checks are done on command-line arguments):

```d
    import bamfile;
    import std.stdio;
    import std.range;
    
    void main(string[] args) {
        auto alignments = BamFile(args[1]).alignments;
        writeln(walkLength(alignments));
    }
```

How to compile it? No need to do that separately! You can just "chmod +x" and add this line at the top of the file:

    #!/usr/bin/rdmd

(More info is at http://dlang.org/rdmd.html, including Windows instructions.)

Rdmd will compile all necessary files in a temporary directory, and make an executable.
Now you can just run it:

    ./count.d ../MYBAMFILE.bam

You might expect it to compile too long. Or to execute too long. Neither of these is true.

Let's try that on 8-core server (thanks to Pjotr Prins for providing this environment):

    $ time ./count.d ../HG00476.chrom11.ILLUMINA.bwa.CHS.low_coverage.20111114.bam
    10585955

    real    0m8.166s
    user    0m30.866s
    sys     0m1.660s

Compare that with latest samtools compiled from trunk:

    $ time ~/samtools/samtools view -c ../HG00476.chrom11.ILLUMINA.bwa.CHS.low_coverage.20111114.bam
    10585955

    real    0m22.347s
    user    0m21.929s
    sys     0m0.420s

Have you noticed the difference? In 8 seconds, the code was compiled and then executed in parallel, using available cores. Yes, the total user time is a bit worse, but that's because some time was spent on compiling, and also we didn't use any compiler flags. You can use rdmd from command line like this:

    rdmd -O -release -inline --build-only --force ./count.d

And then run the produced executable as usual:

```sh
    $ time ./count ../HG00476.chrom11.ILLUMINA.bwa.CHS.low_coverage.20111114.bam
    10585955

    real    0m5.079s
    user    0m22.861s
    sys     0m1.228s
```

The user time is much closer now, eh? (In general, for maximum performance I'd recommend using GDC and gdmd, but that's another topic.)

### Use algorithms from standard library

That's really easy. Suppose you want to filter reads satisfying certain conditions. 
Let's, for instance, count number of alignments which have mapping quality not less than 50:

```d
    #!/usr/bin/rdmd
    import bamfile, std.algorithm, std.range, std.stdio;

    void main(string[] args) {
        auto alignments = BamFile(args[1]).alignments;
        auto filtered = filter!"a.mapping_quality >= 50"(alignments);
        writeln(walkLength(filtered));
    }
```

This is equivalent to samtools <code>-c -q50</code>. The code above also runs in parallel, with no significant change in execution time. Cool, huh? ;-)

### Output reads to BAM file

Counting is not that interesting, let's save them to somewhere. For that, you need to import bamoutput module:
  
```d  
    #!/usr/bin/rdmd
    import bamfile, bamoutput, std.algorithm, std.stream;

    void main(string[] args) {
        auto bam = BamFile(args[1]);
        auto filtered = filter!"a.mapping_quality >= 50"(bam.alignments);
        auto output_stream = new BufferedFile(args[2], FileMode.Out);
        scope(exit) output_stream.close(); // otherwise output file may be truncated
        writeBAM(output_stream,
                 bam.header.text,
                 bam.reference_sequences,
                 filtered,
                 0);                       // compression level -- zero is for so-called 'uncompressed BAM'
    }
```

If you want to use stdout instead, import <code>std.stdio</code> module and create stream as follows:

```d
    auto output_stream = new BufferedFile(stdout.fileno, FileMode.Out, 8192); // the last is buffer size
```

### Modify reads

You can easily change existing tags and add new ones, as well as modifying alignment record fields. The only limitation is that after record is created, you can't change its sequence length. Such decision was made to prevent situation when lengths of sequence and quality data differ.

Example:

```d
    Alignment modifyAlignment(Alignment alignment) { 
        if (alignment["RG"].is_nothing) {
            alignment["RG"] = Value("abc");
            alignment["X1"] = Value(42);
            alignment["X2"] = Value(3.14);
        }
        return alignment;
    }
    ...
    auto alignments = map!modifyAlignment(bam.alignments);
    ...
```

Why does the library use ranges everywhere? Because parallelization is so easy:
 
```d   
    import std.parallelism;
    ...
    auto alignments = taskPool.map!modifyAlignment(bam.alignments, 5000); // tweak chunk size as needed
    ...
```

It might be a bit hard at first to think in terms of ranges, and write them instead of loops, but it offers a lot of benefits. You can apply algorithms from standard library, and combine ranges in various ways. They are the basic building blocks of Phobos, and this library follows the same approach.