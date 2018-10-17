<div class='mp'>
<h2 id="NAME">NAME</h2>
<p class="man-name">
  <code>sambamba-depth</code> - <span class="man-whatis">depth statistics for BAM data</span>
</p>

<h2 id="SYNOPSIS">SYNOPSIS</h2>

<p><code>sambamba-depth region|window|base [options] input.bam  [input2.bam [...]]</code></p>

<h2 id="DESCRIPTION">DESCRIPTION</h2>

<p><code>sambamba-depth</code> requires bams to be coordinate-sorted and indexed.</p>

<p>The tool has three modes: base, region, and window, each name means per which unit to print the statistics.</p>

<h2 id="OPTIONS">OPTIONS</h2>

<dl>
<dt><code>-F, --filter=FILTER</code></dt><dd>set custom filter for alignments; the default value is 'mapping_quality > 0 and not duplicate and not failed_quality_control'</dd>
<dt><code>-o, --output-file=FILENAME</code></dt><dd>output filename (by default /dev/stdout)</dd>
<dt><code>-t, --nthreads=NTHREADS</code></dt><dd>maximum number of threads to use</dd>
<dt><code>-c, --min-coverage=MINCOVERAGE</code></dt><dd>minimum mean coverage for output (default: 0 for region/window, 1 for base)</dd>
<dt><code>-C, --max-coverage=MAXCOVERAGE</code></dt><dd>maximum mean coverage for output</dd>
<dt><code>-q, --min-base-quality=QUAL</code></dt><dd>don't count bases with lower base quality</dd>
<dt><code>--combined</code></dt><dd>output combined statistics for all samples</dd>
<dt><code>-a, --annotate</code></dt><dd>add additional column of y/n instead of skipping records not satisfying the criteria</dd>
<dt><code>-m, --fix-mate-overlaps</code></dt><dd>detect overlaps of mate reads and handle them on per-base basis</dd>
</dl>


<h2 id="EXAMPLES">EXAMPLES</h2>

<p>Get average depth in bam per bed region</p>

<pre><code>$ sambamba-depth region -L example.bed example.bam
</code></pre>

<p>Will output something like this:</p>

<pre><code>
# chrom chromStart      chromEnd        readCount       meanCoverage    sampleName
chr1    157869455       158026560       27562   23.6111 sample1
...
chr22   8901514 9101488 48617   32.9561 sample1
</code></pre>

</div>
