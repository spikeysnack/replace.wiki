![replace](https://github.com/spikeysnack/replace/blob/master/doc/replace.png)
replace
## Rename a list of filenames based upon a matching string and a replacement string.
USAGE

 replace   [-a] [-f] [-n <int>] [-t] [-q] [-v] [match] [replacement] [file list]
          [-h]
          [-u] [-v] [-t]
          [-V]
OPTIONS

        -a    --all      replace all matches in each filename

       -f    --force    do not ask Y/N before renaming files

       -h    --help     print this message

       -n    --num      replace up to n matches per filename

       -t    --test    test mode -- do not actually change filenames

       -q    --quiet   rename files with no output

       -u    --undo    reverse the last run of replace

       -v    --verbose  print out lots of things as they happen

       -V    --version  print out version
DESCRIPTION

replace is a straightforward text substitution program that operates on lists of filenames.

Its syntax is somewhat simpler than the regular expression syntax of the sed and the rename utilities, and it is less dangerous than the tr utility.

There are a few restrictions built in to stop bad things from happening.

PREREQUISITES


required:
         ANSI C compiler
         standard C library and headers
optional: 
         <libgc> garbage collector library (autodetected)


QUICK INSTALL

     make
     sudo make install

     The default installation is: 
     FILE             DIR

     replace          /usr/local/bin
     replace.1        /usr/local/share/man/man1/replace.1
     documentation    /usr/local/share/doc/replace
EXPLANATION

This utility does a chore that can be done with 
the traditional unix tools, but then you have to
know sed regular expressions, and that is a chore 
within itself sometimes.

The most common use for replace 
would be for changing the name of
a group of files in a directory, for some reason. 


replace simply searches a list of filenames given
to it, matches a string in their names, replaces it 
with a replacement string, and renames the files accordingly.

It has a test mode to make sure the replacement is warranted as typed,
protections and warnings agains super-use (use by root or sudo),
and takes some basic precautions like not creating illegal filenames,
not overwriting existing files, and avoiding problematic file names
such as leading dashes or slashes or punctuation marks, and double spaces.


It will also not create the files "." and  ".." , as these are aliases for
the current and parent directory to the current working directory 
in unix-like operating systems. 

Directory names, directories being files themselves, are valid input to replace.

 

INTERACTIVE

Interactive mode is the safest if not the most efficient way to use replace.
It asks the user for a yes or no before each file is renamed.

Force mode (-f) goes ahead without user interaction.
It is quite convenient and fast, but should not be used thoughtlessly or serious messing-up of directories full of files may result.

UNDO

One level of undo is implemented.
When run an undo file is created that can reverse the last run of the program.
The file is placed in the users home directory in the subdirectory ".replace" .
The default undo file name is ).
replace_undo is a plain text file with file name pairs, one pair per line, of
the original file name and the new one. Upon an undo operation, each
line is taken up and the file is renamed from its new name back to 
its original name in a kind of short-cut operation without calculation.
Quick undo is not to be relied on, but it could save some work if and when an oops momemt happens.

Test mode is the recommended way to see what would happen. Please.
FILES

       /usr/local/bin/replace                program binary 

       $HOME/.replace/replace_undo           user undo file (text) 

       /usr/local/share/man/man1/replace.1   man page for replace

       /usr/local/share/doc/replace/         documentation for replace 
EXAMPLES


change all .doc files to .txt because they are actually plain text files. 

$ replace .doc .txt * 

     (The shell expands the asterisk to all files in the dir, and those 
     not matching are ignored. if there was already a .txt file in the directory
     that would be overwriten, the program halts before that happens.)
     (Please see the man page for replace(1) for some more examples.)
 
replace 2105 2015 * 

fix a typo in filenames

replace -t -v -n 2 00 0 *.jpg 

     test only the result(s) of
     replacing a double-zero with a single one
     with a max of two matches per file


 002_CONCERT_007002.jpg ==> O2_CONCERT_07002.jpg


     (hint:  use * for all files in dir)


replace -uvf 
     undo the last rename operation
     print out operations
     do not stop for user input (Y/N)

BUGS


Edge cases:

Substitutions may attempt to rename files to names that already exist in the path.
replace will abort before any files are destroyed or overwritten. 
This could lead to a situation wherein some files are renamed, and some are not.

Multiple sequential runs of the undo function are not reversible.
To redo after an undo you must re-run replace with the original parameters.

The undo file is updated for each successful rename, but only for the last complete run. 
It is recommended to use the -t test flag before any complicated operation.
That way you may judge the results before executing a batch rename command.

COPYRIGHT

Free for non-commercial use.
AUTHOR

author : Chris Reid spikeysnack@gmail.com

SEE ALSO

crop(1)	rename(1)