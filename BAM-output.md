It's very simple because there is exactly one function for BAM output, and it lives in <code>bamoutput</code> module.

The function is <code>writeBAM</code>, and you can guess from its name what it does. By the way, it does compression in parallel, just as invisible as parallel decompression when you iterate over alignment records.

It has quite a lot of parameters, however.

## Stream object

The first one is a stream, an object implementing <code>std.stream.Stream</code> interface. Typically, you would use <code>BufferedFile</code> for that, it can also wrap <code>stdout</code> as follows:

```d
    import std.stream;
    import std.stdio;
    
    auto stdout_stream = new BufferedFile(stdout.fileno, FileMode.Out, 8192);
```

One thing to note is that you should close stream manually, otherwise something may not be flushed (see this 'buffered' part in the class name?). The best way to do that is <code>scope(exit)</code>:

```d
    import std.stream;

    auto file_stream = new BufferedFile("output.bam", FileMode.Out);
    scope(exit) file_stream.close();

    ... // do whatever you want with the stream, 
    ... // after it goes out of scope it will be closed automatically;
    ... // also, no need to worry about exception safety
```

## SAM header and reference sequence information

They go in the same order as in BAM file, so it's easy to remember if you know general BAM file structure.

- header text must be a string
- reference sequence information must be a ReferenceSequenceInfo[] array

Typically, you'll just copy those fields from existing BAM file (<code>bamfile.header.text</code> and <code>bamfile.reference_sequences</code>).

## Range of alignments

It can be an arbitrary InputRange, but its elements must be <code>Alignment</code> structs. It can be produced by generic algorithms from <code>std.algorithm</code> such as <code>filter</code> or <code>map</code>, or you can write your own one.

## Compression level

This last parameter is optional and defaults to... uhm, *default* compression level in Zlib, i.e. -1.

In order to output so-called 'uncompressed' BAM, you use compression level 0. That's how uncompressed BAM is implemented in samtools. Technically, uncompressed BAM still consists of BGZF blocks, and its their contents that are uncompressed.


# Example

```d
    import bamfile, bamoutput, std.algorithm, std.stream;

    void main(string[] args) {
        auto bam = BamFile(args[1]);
        auto filtered = filter!"a.mapping_quality >= 50"(bam.alignments);
        auto output_stream = new BufferedFile(args[2], FileMode.Out);
        scope(exit) output_stream.close(); // otherwise output file can be truncated
        writeBAM(output_stream,
                 bam.header.text,
                 bam.reference_sequences,
                 filtered,
                 0);
    }
```