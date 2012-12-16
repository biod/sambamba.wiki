## Extract functionality from sambamba-merge into a struct/class

This way, it will be easy to accept input from several BAM/SAM files in command-line tools.

## Make a tool for indexing FASTA, or at least reusing index created by samtools

There will be a need to fetch regions from reference sequence, at least for pileup. However, this is not so important nowadays, as many BAM files come with MD tags filled. Alternatively, most reference sequences can be loaded directly into memory due to their relatively small size.

## SNP caller

I have started porting Samtools caller to BioD, but the work is not finished (only mismatches are called). See BioD/bio/bam/snpcallers/maq.d