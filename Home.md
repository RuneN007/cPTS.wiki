Welcome to the cPTS wiki!

## Metadata carving
The cPTS is a tool that tries to identify timestamps that are near co-located, and which therefore may be a potential file or directory metadata structure.

After running this tool the user will have a list of locations of such timestamp entities.

## Semantic parsers
We have developed two semantic parsers, one for Ext4 and one for NTFS. These parses use the locations given by the cPTS tool, and assess if each location could be within a NTFS MFT record or an Ext4 inode. The output from these parsers show the pertinent metadata, and a skilled digital forensic investigator can use the information to recover files.