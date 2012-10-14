## Serial access

Just open your BAM file and use <code>alignments</code> property:

    auto bamfile = BamFile("mybamfile.bam");
    foreach (alignment; bamfile.alignments) {
        ...
    }

## Random access

The library provides opportunity to use BAM index file for random access. It should have the same filename as BAM file, but with different file extension (either .bai or .bam.bai). In this case, it will be automatically loaded. 

In order to avoid decompressing the same block several times, simple FIFO cache is used.

Throughout the library, regions are specified as 0-based, half-open intervals <code>[beg, end)</code>, which are represented in D code as <code>[beg .. end]</code>, using slice syntax. (That is, e.g. <code>[100 .. 200]</code> corresponds to <code>101-200</code> in samtools.)

However, records in BAM file can be aligned to different sequences. Therefore you need to know which reference sequence you want to work with.

### Getting list of reference sequences mentioned in BAM file header

    ReferenceSequenceInfo[] references = bamfile.reference_sequences;
    foreach (seq; references) {
        writeln(seq.name, " ", seq.length);
    }

### Accessing by index

    auto reference = bamfile.reference(4);

### Accessing by name

    auto reference = bamfile["chr2"];

--------------------------------------------------

In both cases, you get <code>ReferenceSequence</code> struct, which has <code>opSlice</code> method defined. That allows you to access region of interest. The returned object is a range of alignments.

    auto alignments = bamfile["chr2"][1000 .. 1500];


