You can build custom validation tools with the library. For that, see files in <code>validation/</code> directory. At the moment, there're two of them, one for alignment record validation, and one for SAM header validation.

It works as follows. If you need to validate, say, alignments, you subclass AbstractAlignmentValidator, implement your own error handlers, and then use its 'validate' method on an alignment. 
When an error is found during validation process, one of <code>onError</code> methods is called. It is passed the entity where the error was encountered, and type of the error (where're several enums defined for that purpose in both <code>validation/alignment.d</code> and <code>validation/samheader.d</code> files).

```d
    class Validator : AbstractAlignmentValidator {
        bool onError(ref Alignment alignment, AlignmentError e) {
            writeln(e, " in read '", alignment.read_name, "'");
            return true;
        }

        bool onError(ref Alignment alignment, CigarError e) {
            writeln("\tCIGAR error: ", e);
            writeln("\t\t   cigar string: ", alignment.cigarString());
            writeln("\t\tsequence length: ", alignment.sequence_length);
            return true;
        }

        bool onError(string key, ref Value value, TagError e) {
            writeln("\tTag error: ", e , " ('", key, "' -> '", value.toSam(), "')");
            return true;
        }
    }
```

All the methods return a boolean value which indicates whether to continue checking current entity or not. For instance, if you're only interested in whether the read is valid or not, you would just set some flag and return false immediately. Another possible use is to restrict the number of error messages per read — you can keep a counter in the subclass instance for that, and return true or false depending on whether it exceeded some limit.