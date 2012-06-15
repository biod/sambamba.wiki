## Serial access

Open your BAM file and use <code>alignments</code> property:

    auto bamfile = BamFile("mybamfile.bam");
    foreach (alignment; bamfile.alignments) {
        ...
    }

It's worth noting that <code>bamfile.alignments</code> keeps its internal state. If you break from the above loop, when you access this range again, it will start iterating from the position where it stopped. In order to reset <code>alignments</code>, use <code>bamfile.rewind()</code> method.

## Random access

The library provides opportunity to use BAM index file for random access. It should have the same filename as BAM file, but with different file extension (either .bai or .bam.bai). In this case, it will be automatically loaded. 

In order to avoid decompressing the same block several times, simple FIFO cache is used.

Throughout the library, regions are specified as 0-based, half-open intervals <code>[beg, end)</code>, which are represented in D code as <code>[beg .. end]</code>, using slice syntax. (That is, e.g. <code>[100 .. 200]</code> corresponds to <code>101-200</code> in samtools.)

But first, you need to specify reference you're going to work with. This can be done in two ways.

### Accessing by index

    ReferenceSequence reference = bamfile.reference(4);

### Accessing by name

    ReferenceSequence reference = bamfile["chr2"];

--------------------------------------------------

In both cases, you get <code>ReferenceSequence</code> struct, which has <code>opSlice</code> method defined. That allows you to access region of interest. The returned object is a range of alignments.

    auto alignments = bamfile["chr2"][1000 .. 1500];


