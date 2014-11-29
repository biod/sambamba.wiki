
  <ol class='man-decor man-head man head'>
    <li class='tl'>sambamba-mileup(1)</li>
    <li class='tc'></li>
    <li class='tr'>sambamba-mileup(1)</li>
  </ol>

  <h2 id="NAME">NAME</h2>
<p class="man-name">
  <code>sambamba-mileup</code> - <span class="man-whatis">make a pileup</span>
</p>

<h2 id="SYNOPSIS">SYNOPSIS</h2>

<p><code>sambamba mpileup</code> <a href="#OPTIONS" title="OPTIONS" data-bare-link="true">OPTIONS</a> &lt;input1.bam> &lt;input2.bam> [...]
                   [--samtools <var>samtools mpileup args</var>]
                   [--bcftools <var>bcftools args</var>]</p>

<h2 id="DESCRIPTION">DESCRIPTION</h2>

<p>Parallel version of samtools mpileup in map-reduce fashion.  Sambamba
splits input BAM files into chunks and feeds them to samtools mpileup
and, optionally, bcftools in parallel.  The chunks are slightly
overlapping so that variant calling should not be impacted by these
manipulations. The obtained results from the multiple processes are
combined as ordered output. Named pipes are created in TMPDIR.</p>

<p>Sambamba mpileup relies on external tools and acts as a multi-core
implementation of samtools + bcftools. Therefore, the following tools
should be present in the PATH:</p>

<pre><code>* samtools
* bcftools (when used)
</code></pre>

<ul>
<li>If --samtools is skipped, samtools mpileup is called with default arguments 'samtools -gu -S -D -d 1000 -L 1000 -m 3 -F 0.0002'.</li>
<li>If --bcftools is used without parameters, bcftools is called as 'bcftools view -Ov'</li>
<li>If --bcftools is skipped, bcftools is not called</li>
</ul>


<h2 id="OPTIONS">OPTIONS</h2>

<ul>
<li><p><code>-F</code>, <code>--filter=FILTER</code>
set custom filter for alignments</p></li>
<li><p><code>-L</code>, <code>--regions=FILENAME</code>
provide BED file with regions
(no need to duplicate it in samtools args);
all input files must be indexed</p></li>
<li><p><code>-o</code>, <code>--output-filename=&lt;STDOUT></code>
specify output filename</p></li>
<li><p><code>-t</code>, <code>--nthreads=NTHREADS</code>
maximum number of threads to use</p></li>
<li><p><code>-b</code>, <code>--buffer-size=4_000_000</code>
chunk size (in bytes)</p></li>
</ul>

