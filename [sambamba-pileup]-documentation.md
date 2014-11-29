<!DOCTYPE html>
<html>
<head>
  <meta http-equiv='content-type' value='text/html;charset=utf8'>
  <meta name='generator' value='Ronn/v0.7.3 (http://github.com/rtomayko/ronn/tree/0.7.3)'>
  <title>sambamba-mileup(1) - make a pileup</title>
  <style type='text/css' media='all'>
  /* style: man */
  body#manpage {margin:0}
  .mp {max-width:100ex;padding:0 9ex 1ex 4ex}
  .mp p,.mp pre,.mp ul,.mp ol,.mp dl {margin:0 0 20px 0}
  .mp h2 {margin:10px 0 0 0}
  .mp > p,.mp > pre,.mp > ul,.mp > ol,.mp > dl {margin-left:8ex}
  .mp h3 {margin:0 0 0 4ex}
  .mp dt {margin:0;clear:left}
  .mp dt.flush {float:left;width:8ex}
  .mp dd {margin:0 0 0 9ex}
  .mp h1,.mp h2,.mp h3,.mp h4 {clear:left}
  .mp pre {margin-bottom:20px}
  .mp pre+h2,.mp pre+h3 {margin-top:22px}
  .mp h2+pre,.mp h3+pre {margin-top:5px}
  .mp img {display:block;margin:auto}
  .mp h1.man-title {display:none}
  .mp,.mp code,.mp pre,.mp tt,.mp kbd,.mp samp,.mp h3,.mp h4 {font-family:monospace;font-size:14px;line-height:1.42857142857143}
  .mp h2 {font-size:16px;line-height:1.25}
  .mp h1 {font-size:20px;line-height:2}
  .mp {text-align:justify;background:#fff}
  .mp,.mp code,.mp pre,.mp pre code,.mp tt,.mp kbd,.mp samp {color:#131211}
  .mp h1,.mp h2,.mp h3,.mp h4 {color:#030201}
  .mp u {text-decoration:underline}
  .mp code,.mp strong,.mp b {font-weight:bold;color:#131211}
  .mp em,.mp var {font-style:italic;color:#232221;text-decoration:none}
  .mp a,.mp a:link,.mp a:hover,.mp a code,.mp a pre,.mp a tt,.mp a kbd,.mp a samp {color:#0000ff}
  .mp b.man-ref {font-weight:normal;color:#434241}
  .mp pre {padding:0 4ex}
  .mp pre code {font-weight:normal;color:#434241}
  .mp h2+pre,h3+pre {padding-left:0}
  ol.man-decor,ol.man-decor li {margin:3px 0 10px 0;padding:0;float:left;width:33%;list-style-type:none;text-transform:uppercase;color:#999;letter-spacing:1px}
  ol.man-decor {width:100%}
  ol.man-decor li.tl {text-align:left}
  ol.man-decor li.tc {text-align:center;letter-spacing:4px}
  ol.man-decor li.tr {text-align:right;float:right}
  </style>
</head>
<!--
  The following styles are deprecated and will be removed at some point:
  div#man, div#man ol.man, div#man ol.head, div#man ol.man.

  The .man-page, .man-decor, .man-head, .man-foot, .man-title, and
  .man-navigation should be used instead.
-->
<body id='manpage'>
  <div class='mp' id='man'>

  <div class='man-navigation' style='display:none'>
    <a href="#NAME">NAME</a>
    <a href="#SYNOPSIS">SYNOPSIS</a>
    <a href="#DESCRIPTION">DESCRIPTION</a>
    <a href="#OPTIONS">OPTIONS</a>
    <a href="#BUGS">BUGS</a>
  </div>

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


<h2 id="BUGS">BUGS</h2>


  <ol class='man-decor man-foot man foot'>
    <li class='tl'></li>
    <li class='tc'>November 2014</li>
    <li class='tr'>sambamba-mileup(1)</li>
  </ol>

  </div>
</body>
</html>
