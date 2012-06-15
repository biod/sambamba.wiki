# Creating alignment from scratch

Pass read name, sequence, and array of cigar operations to the constructor:

    auto alignment = Alignment("READ12345", "AAACTGC", [CigarOperation(7, 'M')]);

Then you can set any other field. Quality data is filled with 0xFF at creation, and all fields which have default values mentioned in SAM/BAM specification are initialized with these values as well.

After creation, you CAN change sequence or quality BUT they have to be of the same length as initial sequence.

The following fields can be read/set:
 - ref_id 
 - position
 - mapping_quality
 - flag (however, using flag setters instead is recommended, read below)
 - next_ref_id
 - next_pos
 - template_length 
 - read_name
 - cigar
 - sequence
 - phred_base_quality

### Modifying tags

<code>alignment["X9"] = Value(3.14)</code> will set <code>X9</code> tag to float value 3.14. Value can be constructed from any type mentioned in specification (char/string/integer/float/array of numbers). 

The code above will look if tag with such name exists, and if so, replace its value, otherwise append new tag to the end. To check whether tag exists or not, use <code>if (alignment["X9"].is_nothing) ... </code> syntax. Value type was allowed to hold <code>null</code> just for this purpose. However, you're not allowed to set tag to nothing.

(removing tags is not supported yet)

### Iterating over all tags

Sometimes, you need to loop over tags. For that, use the following syntax:

    foreach (tag, value; alignment) {
        ...
    } 

Here tag will contain key as a string, and value will contain Value struct.

### Extracting D type from Value

You can use <code>std.conv.to</code> to cast value to type it holds (currently, no type conversions are done):

    Value v = "abcd";
    assert(v.is_string);
    auto str = to!string(v);

    v = [1, 2, 3];
    assert(v.tag == GetTypeTag!(int[]));
    int[] values = to!(int[])(values);

### Setting alignment flags.

You can read/set the following flags:

 - is_paired
 - proper_pair
 - is_unmapped
 - mate_is_unmapped
 - is_reverse_strand
 - mate_is_reverse_strand
 - is_first_of_pair
 - is_second_of_pair
 - is_secondary_alignment
 - failed_quality_control
 - is_duplicate

Example:

    alignment.failed_quality_control = true;
    alignment.is_unmapped = true;

### Accessing sequence data

You'll typically use <code>sequence()</code> method which returns range of characters. 

    string seq = to!string(alignment.sequence());

The reason this is a range, not a string, is that sequence is stored as array of packed characters (4 bits per each) as in uncompressed BAM file. This array is available through <code>raw_sequence_data</code> property in case you want to use it. You wouldn't want to allocate memory for string when you just want to print all characters, it would be much less efficient. If necessary, just use <code>std.conv.to</code> to get a string.

### CIGAR string

There's a convenient method <code>cigarString()</code> which returns just what it says. Although, it's not very efficient, you should use it mostly for unittests :-)

The better way is to access array of CigarOperation using <code>cigar</code> property:

    foreach (op; alignment.cigar)
        write(op.length, op.operation);

Here, <code>length</code> is length of operation, and <code>operation</code> is operation code (such as 'M' or 'X').

You can create CigarOperation struct providing these two values to the constructor. It will automatically check that length is less than 2^28.