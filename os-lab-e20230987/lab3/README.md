# Lab 3: Wildcards, Hard Links and Symbolic Links

- Student: gic-sok-makara (e20230987)
- Values: name=maple, tag=backup, v1=598, v2=609

## Core 1: Wildcards
- `notes/*.txt` matched maple1.txt, maple2.txt and maple12.txt, not the hidden .maple.txt or maple.log.
- `notes/"$name"?.txt` matched only maple1.txt and maple2.txt, because ? is exactly one character.
- `'notes/*.txt'` printed the pattern itself, because quotes stop expansion.

## Core 2: Rename, break, reuse the old name
- After renaming maple.txt to maple-backup.txt, the hard link still read version 598.
- The symbolic link was dangling: "No such file or directory".
- After creating a new maple.txt, the symbolic link read version 609 and the hard link still read 598.
- What surprised me: the symbolic link worked again but read a different file.

## Core 3: Repair
- I removed maple-soft.txt and recreated it with `ln -s "$name-$tag.txt" "$name-soft.txt"`.
- It then read version 598 again. See evidence/links.txt.
