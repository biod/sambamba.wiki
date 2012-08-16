# Functionality

## Viewing SAM/BAM

<table>
  <tr>
    <th>Feature</th><th>sambamba view</th><th>samtools view</th><th>Notes</th>
  </tr>
  <tr>
     <td>BAM support</td><td bgcolor="Green">Full</td><td bgcolor="Lime">Full</td><td></td>
  </tr>
  <tr>
     <td>SAM support</td><td bgcolor="Lime">Full</td><td bgcolor="Lime">Full</td><td>sambamba skips (syntactically) invalid tags and sets invalid fields to default values</td>
  </tr>
  <tr>
     <td>Error messages</td><td bgcolor="Lime">Descriptive</td><td bgcolor="Yellow">Incomplete</td><td>Where samtools says just 'truncated file', sambamba prints detailed error message with a description what is wrong with BAM file</td>
  </tr>
  <tr>
     <td>Multithreaded BAM decompression</td><td bgcolor="Lime">Yes</td><td bgcolor="Red">No</td><td></td>
  </tr>
  <tr>
     <td>Non-seekable file stream support</td><td bgcolor="Lime">Yes</td><td bgcolor="Lime">Yes</td><td></td>
  </tr>
  <tr>
     <td>Skipping invalid reads</td><td bgcolor="Lime">Optional</td><td bgcolor="Red">No</td><td>Sambamba library also includes a module for creating custom validation tools</td>
  </tr>
  <tr>
     <td>Filtering</td><td bgcolor="Lime">Powerful</td><td bgcolor="Yellow">Limited</td><td>sambamba view comes with a simple <a href="https://github.com/lomereiter/sambamba/wiki/%5Bsambamba-view%5D-Filter-expression-syntax">query language</a> for filtering alignments</td>
  </tr>
  <tr>
     <td>JSON output</td><td bgcolor="Lime">Yes</td><td bgcolor="Red">No</td><td>useful for interacting with scripting languages</td>
  </tr>
  <tr>
     <td>Progressbar</td><td bgcolor="Lime">Optional</td><td bgcolor="Red">No</td><td></td>
  </tr>
</table>

## Other tools

<table>
  <tr>
    <th>Feature</th><th>sambamba</th><th>samtools</th>
  </tr>
  <tr>
    <td>Indexing</td><td>Yes, multithreaded</td><td>Yes, single-threaded</td>
  </tr>
  <tr>
    <td>Merging BAM files</td><td>Yes, multithreaded decompression and compression</td><td>Yes, compression is multithreaded</td>
  </tr>
  <tr>
    <td>Automatic SAM header merging</td><td>Yes</td><td>No</td>
  </tr>
  <tr>
    <td>Multithreaded BAM file external sort</td><td>Yes</td><td>Yes</td>
  </tr>
  <tr>
    <td>Flag statistics</td><td>Yes, multithreaded</td><td>Yes, single-threaded</td>
  </tr>
  <tr>
    <td colspan="3">(other utilities available in samtools are not implemented in sambamba)
  </tr>
</table>

# Performance

Here are some benchmarks on two configurations:

* Intel Atom N450 @ 1.66GHz (1 core with hyperthreading), 1GB of RAM
* 2x Intel Xeon E5310 @ 1.60GHz (8 cores without hyperthreading), 8GB of RAM

On both machines, sambamba was built with GDC compiler (which is used for building debian packages), and samtools was built with its default makefile using gcc -02.

Tools were tested on HG00125.chrom20.ILLUMINA.bwa.GBR.low_coverage.20111114.bam (denoted by $FILENAME in command lines), 301MB in size.

<table>
  <tr>
    <th colspan='8'>
      Indexing BAM file (empty file cache)
    </th>
  </tr>
  <tr>
    <th colspan='4' width='50%'>
      sambamba index $FILENAME
    </th>
    <th colspan='4' width='50%'>
      samtools index $FILENAME
    </th>
  </tr>
  <tr>
    <th>Configuration</th>
    <th>Time</th>
    <th>Memory usage</th>
    <th>CPU load</th>
    <th>Configuration</th>
    <th>Time</th>
    <th>Memory usage</th>
    <th>CPU load</th>
  </tr>
  <tr>
    <td>
      Intel Atom N450
    </td>
    <td>
      12.29s
    </td>
    <td>
      32MB
    </td>
    <td>
      147%
    </td>
    <td>
      Intel Atom N450
    </td>
    <td>
      13.6s
    </td>
    <td>
      1.4MB
    </td>
    <td>
      92%
    </td>
  </tr>
  <tr>
    <td>
      2x Intel Xeon E5310
    </td>
    <td>
      6.96s
    </td>
    <td>
      32MB
    </td>
    <td>
      139%
    </td>
    <td>
      2x Intel Xeon E5310
    </td>
    <td>
      8.73s
    </td>
    <td>
      1.4MB
    </td>
    <td>
      93%
    </td>
  </tr>
  <tr>
    <th colspan='8'>
      Indexing BAM file (file fully cached into RAM)
    </th>
  </tr>
  <tr>
    <th colspan='4' width='50%'>
      sambamba index $FILENAME
    </th>
    <th colspan='4' width='50%'>
      samtools index $FILENAME
    </th>
  </tr>
  <tr>
    <th>Configuration</th>
    <th>Time</th>
    <th>Memory usage</th>
    <th>CPU load</th>
    <th>Configuration</th>
    <th>Time</th>
    <th>Memory usage</th>
    <th>CPU load</th>
  </tr>
  <tr>
    <td>
      Intel Atom N450
    </td>
    <td>
      9.43s
    </td>
    <td>
      32MB
    </td>
    <td>
      188%
    </td>
    <td>
      Intel Atom N450
    </td>
    <td>
      12.08s
    </td>
    <td>
      1.4MB
    </td>
    <td>
      99%
    </td>
  </tr>
  <tr>
    <td>
      2x Intel Xeon E5310
    </td>
    <td>
      2.21s
    </td>
    <td>
      32MB
    </td>
    <td>
      433%
    </td>
    <td>
      2x Intel Xeon E5310
    </td>
    <td>
      7.98s
    </td>
    <td>
      1.4MB
    </td>
    <td>
      100%
    </td>
  </tr>
  <tr>
    <th colspan='8'>
      Filtering reads from a region, with BAM output (empty file cache)
    </th>
  </tr>
  <tr>
    <th colspan='4' width='50%'>
      sambamba view -f bam $FILENAME 20:10,000,000-20,000,000 -F "mapping_quality >= 50" -o test.bam
    </th>
    <th colspan='4' width='50%'>
      samtools view -b $FILENAME 20:10,000,000-20,000,000 -q50 -o test.bam
    </th>
  </tr>
  <tr>
    <th>Configuration</th>
    <th>Time</th>
    <th>Memory usage</th>
    <th>CPU load</th>
    <th>Configuration</th>
    <th>Time</th>
    <th>Memory usage</th>
    <th>CPU load</th>
  </tr>
  <tr>
    <td>
      Intel Atom N450
    </td>
    <td>
      22.96s
    </td>
    <td>
      90MB
    </td>
    <td>
      98%
    </td>
    <td>
      Intel Atom N450
    </td>
    <td>
      23.16s
    </td>
    <td>
      1.8MB
    </td>
    <td>
      96%
    </td>
  </tr>
  <tr>
    <td>
      2x Intel Xeon E5310
    </td>
    <td>
      5.24s
    </td>
    <td>
      90MB
    </td>
    <td>
      250%
    </td>
    <td>
      2x Intel Xeon E5310
    </td>
    <td>
      10.83s
    </td>
    <td>
      1.8MB
    </td>
    <td>
      98%
    </td>
  </tr>
  <tr>
    <th colspan='8'>
      Counting reads from a region (file fully cached into RAM)
    </th>
  </tr>
  <tr>
    <th colspan='4' width='50%'>
      sambamba view $FILENAME -c -F "[RG] == 'ERR016156' and proper_pair and first_of_pair and not duplicate" 20:1000000-3000000
    </th>
    <th colspan='4' width='50%'>
      samtools view $FILENAME -c -r 'ERR016156' -f66 -F1024 20:1000000-3000000
    </th>
  </tr>
  <tr>
    <th>Configuration</th>
    <th>Time</th>
    <th>Memory usage</th>
    <th>CPU load</th>
    <th>Configuration</th>
    <th>Time</th>
    <th>Memory usage</th>
    <th>CPU load</th>
  </tr>
  <tr>
    <td>
      Intel Atom N450
    </td>
    <td>
      0.53s
    </td>
    <td>
      50MB
    </td>
    <td>
      144%
    </td>
    <td>
      Intel Atom N450
    </td>
    <td>
      0.42s
    </td>
    <td>
      1.3MB
    </td>
    <td>
      99%
    </td>
  </tr>
  <tr>
    <td>
      2x Intel Xeon E5310
    </td>
    <td>
      0.20s
    </td>
    <td>
      50MB
    </td>
    <td>
      208%
    </td>
    <td>
      2x Intel Xeon E5310
    </td>
    <td>
      0.27s
    </td>
    <td>
      1.5MB
    </td>
    <td>
      100%
    </td>
  </tr>
</table>

## Conclusion

As you can see, `sambamba` exploits parallelism where `samtools` does not. The faster the storage you use, the more the speedup is (see results for indexing).

However, there're some drawbacks at the moment. Memory usage is higher due to extensive use of various buffers, and region queries are slower in some cases (though not much, about 10-20%). 