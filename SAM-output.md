In order to serialize records to SAM format, use <code>sam.serialize</code> module.

You're mostly interested in two functions from there: <code>toSam</code>, which returns string representation of alignment, and <code>serialize</code> which allows to serialize alignment to stream.

Why would you want to use the latter when you can use, for instance, <code>writeln(toSam(alignment))</code>? Because it's faster. Every <code>toSam()</code>call allocates memory for the returned string, whereas with <code>serialize</code> you can avoid any memory allocations whatsoever. 

Serialization functions are superfast (unless you pass extremely large alignments to them). The reason why is they build string on stack, not on heap. That's possible because typically alignment records are small enough to not cause stack overflow. So if you serialize alignment to <code>stdout</code> like that: <code>serialize(alignment, stdout)</code>, the string is built on stack and then written to stream with one <code>fwrite</code> call. And then you use <code>writeln(toSam(alignment))</code>, the string is allocated which is completely unnecessary in this case.

### serialize

Is better suited for pipelining purposes. Since D streams cause too much overhead, you should use good old <code>FILE*</code> pointers coming from C stdio library:

    import std.c.stdio : stdout; // DON'T CONFUSE with std.stdio.stdout!
    import bamfile, sam.serialize;

    void main() {
        foreach (alignment; BamFile("mybamfile.bam").alignments) 
            serialize(alignment, stdout), fputc('\n', stdout);
    }

Instead of using <code>std.c.stdio.stdout</code> directly, you can use <code>std.stdio</code>. For that, you should use <code>getFP()</code> method of <code>std.stdio.File</code>. For example, <code>std.stdio.stdout.getFP()</code> is exactly the same as <code>std.c.stdio.stdout</code> (except you must cast it to FILE*).

### to_sam

Is better suited for assertions in unit tests, or maybe some GUI applications where you have to keep string in memory.