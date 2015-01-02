### Structure Layout 5 (SL5; STS/K2 V1)

SL5 is a read-only filing system intended to help bootstrap STS into a usable, self-hosting operating system.
Four previous iterations of the SL-family of filing systems once existed;
their details, however, are lost to history.

#### Overall Structure

Since it's optimized for read-only access, its on-device structure is very simple.

Sectors 0 and 1 hold a 1024-byte bootstrap program.  Together, these two sectors serve the same purpose as the MBR in a disk formatted for use with IBM PC-compatible computers.

Sectors 2 through 31 hold a 15KiB program which serves either as a 2nd-stage bootstrap routine, or as a kernel image.  STS/K2 fits entirely in 12KiB, and so doesn't require a 2nd-stage bootstrap.

Starting at sector 32, we find the Volume Table of Contents (VTOC).
This structure serves the role of a root directory, mapping filenames to regions of storage.
It's composed of a vector of sectors, each in turn, holding a vector of eight mappings.

The first sector of the VTOC holds some significance.
In it, we find three special entries:

* `$IPL` provides a mapping for sectors 0 and 1, thus reserving those sectors against accidental overwrite.
* `$SYS` provides a mapping for sectors 2 through at most 31, thus reserving the 2nd-stage bootstrap and/or kernel space against accidental overwrite.
* `$DIR` provides a mapping for sectors 32 through however many is reserved for the VTOC.  This prevents the VTOC itself from being accidentally overwritten.

These three files need not appear in any special order;
SL5 merely requires that they appear in the first VTOC sector.

After the VTOC, space may be used as required to hold files.

#### VTOC Directory Entry

A single directory entry consumes 64 bytes of space.
Since 512 bytes comprises a sector, it follows that a single VTOC sector holds 8 entries.

SL5 supports filenames up to 47 characters long.
The first byte of the directory entry holds the filename length.
Unused filename bytes remain undefined;
for future compatibility, ignore them when reading, but write NULs ($00) when creating new entries.

The final 16 bytes of a directory entry holds administrative information for the file.
Byte 48 holds the kind of file recorded by the directory entry.
Currently, three kinds of files exist:
0 means this VTOC entry is empty (in which case, the filename is meaningless),
1 means it's a normal file,
and 2 means it's a volume label.
STS/K2 currently doesn't do anything with volume labels;
I originally wanted to use them for volume names on the command-line interface (e.g., WorkDisk:), a la Tripos.

    0 const, dirtype_empty
    1 const, dirtype_file
    2 const, dirtype_volumelabel

Byte 49 has no use and remains undefined.

Bytes 50-51 hold the starting sector for the extent containing the data in the file.  Bytes 52-53 hold the ending sector.  The length of the file, at least to a sector granularity, may be computed by simply subtracting these two little-endian words, and adding 1.  Note that the starting and ending sector fields may hold the same value (e.g., as with files 512 bytes or less in length).

Bytes 54 through 63 remains undefined as well.

Structurally, the fields of a VTOC entry appear below:

     0 const, dir_filenamelen
     1 const, dir_filename
    48 const, dir_type
    50 const, dirt1_starts
    52 const, dirt1_ends
