Sambamba-view supports custom filtering for alignment records. This wiki page describes syntax of filter expressions which are provided by the user with <code>--filter</code> command-line option.

## Syntax overview

A _filter expression_ is a number of _basic conditions_ linked by <code>**and**</code>, <code>**or**</code>, <code>**not**</code> logical operators, and enclosed in parentheses where needed.

_Basic condition_ is a one for a single record field, tag, or flag.

You can use <code>==</code>, <code>!=</code>, <code>&gt;</code>, <code>&lt;</code>, <code>&gt;=</code>, <code>&lt;=</code> comparison operators for both integers and strings. 

Strings are delimited by single quotes, if you need a single quote inside a string, escape it with <code>\\</code>.

### Examples of filter expressions

    mapping_quality >= 30 and ([RG] =~ /^abcd/ or [NM] == 7)
    read_name == 'abc\'def'

## Basic conditions for flags
    
The following flag names are recognized:
  * paired
  * proper_pair
  * unmapped
  * mate_is_unmapped
  * reverse_strand
  * mate_is_reverse_strand
  * first_of_pair
  * second_of_pair
  * secondary_alignment
  * failed_quality_control
  * duplicate

### Example

    not (unmapped or mate_is_unmapped) and first_of_pair

## Basic conditions for fields

Conditions for integer and string fields are supported.

List of integer fields:
  * ref_id
  * position
  * mapping_quality
  * sequence_length
  * mate_ref_id
  * mate_position
  * template_length

List of string fields:
  * read_name
  * sequence
  * cigar

### Example

    ref_id == 3 and mapping_quality >= 50 and sequence_length >= 80

## Basic conditions for tags

Tags are denoted by their names in square brackets, for instance, <code>[RG]</code> or <code>[Q2]</code>. They support conditions for both integers and strings, i.e. the tag must also hold value of the corresponding type.

In order to do filtering based on the presence of a particular tag, you can use special <code>**null**</code> value.

### Example

    [RG] != null and [AM] == 37