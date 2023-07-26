## General
This script requires python 3.
## Arguments

### `-m` `--mode`: Mode to use when filtering

**Choices**

* `include`: This will only include strings that match your regex
* `exclude`: This will exclude any string that matches your regex
* `cut`: This will cut the matched regex string from your wordlist ```Example: the regex "[0-9]" will turn "password1" into "password"```

***

### `-p` `--patternfile`: File to read regexes from
**If you specify this option, you don't need the `-r` option**

**Description**: This will make `listMin` read regex patterns separated by line from a file

***

### `-s` `--saveorder`: Keeps the outputted wordlist in the same order as the input wordlist

***

### `-l` `--lowercase`: Converts every line of the wordlist to lowercase

***