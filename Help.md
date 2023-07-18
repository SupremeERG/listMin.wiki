## General
This script requires python 3.
## Arguments

### `-m` `--mode`: Mode to use when filtering

**Choices**

* `include`: This will only include strings that match your regex
* `exclude`: This will only include strings that don't match your regex

***

### `-p` `--patternfile`: File to read regexes from
**If you specify this option, you don't need the `-r` option**

**Description**: This will make `listMin` read regex patterns separated by line from a file

***