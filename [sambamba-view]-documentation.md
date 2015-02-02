
<div class='mp'>
<h2 id="NAME">NAME</h2>
<p class="man-name">
  <code>sambamba-view</code> - <span class="man-whatis">tool for extracting information from SAM/BAM/CRAM files</span>
</p>

<h2 id="SYNOPSIS">SYNOPSIS</h2>

<p><code>sambamba-view</code> <a href="#OPTIONS" title="OPTIONS" data-bare-link="true">[OPTIONS]</a> &lt;input.bam | input.sam> [region1 [...]]</p>

<h2 id="DESCRIPTION">DESCRIPTION</h2>

<p><code>sambamba-view</code> allows to efficiently view and filter BAM file for alignments
satisfying various conditions, as well as access its SAM header and
information about reference sequences. In order to make these data
readily available for consumption by scripts in Perl/Python/Ruby,
JSON output is provided.</p>

<p>By default, the tool expects BAM file as an input.
In order to work with SAM file, specify <code>-S</code>|<code>--sam-input</code> command-line
option, the tool does NOT try to guess file format from extension.
Beware that when reading SAM, the tool will skip tags which don't conform
to the SAM/BAM specification, and set invalid fields to their default values.
However, only syntax is checked, use <code>--valid</code> for full validation.</p>

<p>
CRAM functionality has been added recently. For more information on VIEW, see also the 
<a href="http://samtools.sourceforge.net/samtools.shtml">original samtools documentation</a>.</p>

<h2 id="FILTERING">FILTERING</h2>

<p>Filtering is presented in two ways. First, you can specify a condition
with <code>-F</code> option, using a special language for filtering, described 
<a href=https://github.com/lomereiter/sambamba/wiki/%5Bsambamba-view%5D-Filter-expression-syntax>here</a></p>

<p>Second, if you have an indexed BAM file, several regions can be specified as well.
The syntax for regions is the same as in samtools: <var>chr</var>:<var>beg</var>-<var>end</var> where <var>beg</var> and <var>end</var>
are 1-based start and end of a closed-end interval on the reference <var>chr</var>.</p>

<h2 id="JSON">JSON</h2>

<p>Alignment record JSON representation is a hash with keys 'qname', 'flag', 'rname', 'pos', 'mapq',
'cigar', 'rnext', 'qual', 'tags', e.g.</p>

<p>{"qname":"EAS56_57:6:190:289:82","flag":69,"rname":"chr1","pos":100,<br />
 "mapq":0,"cigar":"*","rnext":"=","pnext":100,"tlen":0,<br />
 "seq":"CTCAAGGTTGTTGCAAGGGGGTCTATGTGAACAAA",<br />
 "qual":[27,27,27,22,27,27,27,26,27,27,27,27,27,27,27,27,23,26,26,27,<br />
 22,26,19,27,26,27,26,26,26,26,26,24,19,27,26],"tags":{"MF":192}}</p>

<p>This format may change in the future versions for performance reasons.</p>

<h2 id="OPTIONS">OPTIONS</h2>

<dl>
<dt><code>-F</code>, <code>--filter</code>=<var>FILTER</var>:</dt><dd><p></p>

<pre><code>Set custom filter for alignments.
</code></pre></dd>
<dt><code>-f</code>, <code>--format</code>=<var>FORMAT</var>:</dt><dd><p></p>

<pre><code>Specify output format. &lt;FORMAT> must be one of sam, bam, or json (in lowercase).
Default one is SAM.
</code></pre></dd>
<dt><code>-h</code>, <code>--with-header</code>:</dt><dd><p></p>

<pre><code>Print SAM header before reads. This is always done for BAM output.
</code></pre></dd>
<dt><code>-H</code>, <code>--header</code>:</dt><dd><p></p>

<pre><code>Print only SAM header to STDOUT. If &lt;FORMAT> is sam or bam, its text version is
printed, otherwise JSON object is written.
</code></pre></dd>
<dt><code>-I</code>, <code>--reference-info</code>:</dt><dd><p></p>

<pre><code>Output to STDOUT reference sequence names and lengths in JSON (see [EXAMPLES][]).
</code></pre></dd>
<dt><code>-c</code>, <code>--count</code>:</dt><dd><p></p>

<pre><code>Output to STDOUT only the number of matching records, -hHI options are ignored.
</code></pre></dd>
<dt><code>-v</code>, <code>--valid</code>:</dt><dd><p></p>

<pre><code>Output only valid reads.
</code></pre></dd>
<dt><code>-S</code>, <code>--sam-input</code>:</dt><dd><p></p>

<pre><code>Specify that the input is SAM file (default is BAM for all operations).
</code></pre></dd>
<dt><code>-p</code>, <code>--show-progress</code>:</dt><dd><p></p>

<pre><code>Show progressbar in STDERR. Works only for BAM files, and with no regions
specified, i.e. only when reading full file.
</code></pre></dd>
<dt><code>-l</code>, <code>--compression-level</code>=<var>COMPRESSION_LEVEL</var>:</dt><dd><p></p>

<pre><code>Set compression level for BAM output, a number from 0 to 9.
</code></pre></dd>
<dt><code>-o</code>, <code>--output-filename</code>=<var>FILENAME</var>:</dt><dd><p></p>

<pre><code>Specify output filename (by default everything is written to STDOUT).
</code></pre></dd>
</dl>


<h2 id="EXAMPLES">EXAMPLES</h2>

<p>  Print basic reference sequence information:</p>

<pre><code> $ sambamba-view --reference-info ex1_header.bam
 [{"name":"chr1","length":1575},{"name":"chr2","length":1584}]
</code></pre>

<p>  Count reads with mapping quality not less than 50:</p>

<pre><code> $ sambamba-view -c -F "mapping_quality &gt;= 50" ex1_header.bam
 3124
</code></pre>

<p>  Count properly paired reads overlapping 100..200 on chr1:</p>

<pre><code> $ sambamba-view -c -F "proper_pair" ex1_header.bam chr1:100-200
 39
</code></pre>

<p>  Output header in JSON format:</p>

<pre><code> $ sambamba-view --header --format=json ex1_header.bam
 {"format_version":"1.3","rg_lines":[],  
  "sq_lines":[{"sequence_length":1575,"species":"","uri":"",  
  "sequence_name":"chr1","assembly":"","md5":""},  
  {"sequence_length":1584,"species":"","uri":"",  
  "sequence_name":"chr2","assembly":"","md5":""}],  
  "sorting_order":"coordinate","pg_lines":[]}
</code></pre>

<h2 id="BUGS">BUGS</h2>

<p>There's no way to see validation error messages or
to set validation stringency at the moment.</p>

</div>
