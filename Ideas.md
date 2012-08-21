## Extract functionality from sambamba-merge into a struct/class

This way, it will be easy to accept input from several BAM/SAM files in command-line tools

## Make a tool for indexing FASTA, or at least reusing index created by samtools

There will be a need to fetch regions from reference sequence, at least for pileup.

## Provide a way to iterate over reference bases

Let's call it 'PileupRange' for the time being. It should be something like 
    
    foreach (column; pileup(bam, bam[chr][beg .. end])) {
        ...
        foreach (read; column) {
           ...
        }
    }

## SNP calling

Investigate how to compute and use BAQ.

Ideally, I want to be able to write

    foreach (snp; callSNP(bam, alignments)) {
        ...
    }