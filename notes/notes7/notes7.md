# Notes 7 - Wildcards & Brace Expansion

## What are wildcards?

Wildcards are special characters used in Linux to match filenames and directories based on patterns. They allow users to work with multiple files without typing each filename individually.

## The * Wildcard

The * wildcard matches zero or more characters.

### Examples

- `ls *.txt` - Lists all files ending in .txt.
- `ls random*` - Lists all files starting with random.
- `ls *sample*` - Lists all files containing sample.

## The ? Wildcard

The ? wildcard matches exactly one character.

### Examples

- `ls file?.txt` - Lists files with one character after file.
- `ls *.???` - Lists files with a three-character extension.
- `ls sample?.*` - Lists files starting with sample followed by one character before the extension.

## The [] Wildcard

The [] wildcard matches one character from a specified set or range.

### Examples

- `ls file[123].txt` - Lists file1.txt, file2.txt, and file3.txt if they exist.
- `ls [a-z]*` - Lists files starting with a character in the lowercase letter range.
- `ls [0-9]*` - Lists files starting with a number.

## The [!] Wildcard

The [!] wildcard matches a character that is not in the specified set.

### Examples

- `ls [!0-9]*` - Lists files that do not start with a number.
- `ls [!aeiouAEIOU]*` - Lists files that do not start with a vowel.
- `ls file[!123].txt` - Lists matching files that do not have 1, 2, or 3 after file.

## Character Classes

Character classes can be used inside brackets to match specific types of characters.

### Examples

- `ls [[:lower:]]*` - Lists files starting with a lowercase letter.
- `ls [[:upper:]]*` - Lists files starting with an uppercase letter.
- `ls [[:punct:]]*` - Lists non-hidden files starting with punctuation.

## Brace Expansion

Brace expansion generates multiple strings from a pattern. It can be used with the mkdir command to create multiple directories at the same time.

### Example 1

Command:

`mkdir -p wallpapers/cars/{1080p,2k,4k}`

Directory structure:

    wallpapers/
    └── cars
        ├── 1080p
        ├── 2k
        └── 4k

### Example 2

Command:

`mkdir -p assets/{imgs,video}/{large,small}`

Directory structure:

    assets/
    ├── imgs
    │   ├── large
    │   └── small
    └── video
        ├── large
        └── small

### Example 3

Command:

`mkdir -p music/{jazz,rock}/{mp3files,videos,oggfiles}/new`

This command creates multiple directories and subdirectories using a single command.

## Conclusion

Wildcards and brace expansion make it easier to manage files and directories in Linux. Wildcards are used for pattern matching, while brace expansion generates multiple names. Both help save time and reduce the number of commands needed.
