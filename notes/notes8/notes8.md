# Notes 9 - Handling Text Files Part 2

## The grep Command

### Definition
The `grep` command searches for lines that match a specific pattern inside a text file.

### Usage/Formula

```bash
grep [options] "pattern" filename
```

### Examples

Search for the word root:

```bash
grep "root" /etc/passwd
```

Search without being case-sensitive:

```bash
grep -i "error" access.log
```

Display lines that do not contain SUCCESS:

```bash
grep -v "SUCCESS" access.log
```

## The awk Command

### Definition
The `awk` command is used to process text, extract fields, and format information.

### Usage/Formula

```bash
awk [options] 'pattern {action}' filename
```

### Examples

Display the first field:

```bash
awk '{print $1}' access.log
```

Display usernames and endpoints:

```bash
awk '{print $3, $4}' access.log
```

Display usernames from /etc/passwd:

```bash
awk -F ':' '{print $1}' /etc/passwd
```

## The sed Command

### Definition
The `sed` command is a stream editor used to search, replace, delete, and modify text.

### Usage/Formula

```bash
sed [options] 'command' filename
```

### Examples

Replace the first occurrence of Linux on each line:

```bash
sed 's/Linux/Debian/' file.txt
```

Replace all occurrences of Linux:

```bash
sed 's/Linux/Debian/g' file.txt
```

Delete the first line from the displayed output:

```bash
sed '1d' file.txt
```

## The Pipe (|)

### Definition
The pipe sends the standard output of one command to the standard input of another command.

### Usage/Formula

```bash
command1 | command2
```

### Examples

List files and sort them:

```bash
ls | sort
```

Display the first five usernames:

```bash
cut -d ':' -f 1 /etc/passwd | head -n 5
```

Count the number of successful events:

```bash
grep "SUCCESS" access.log | wc -l
```

## Output Redirection (>)

### Definition
The > operator saves the output of a command to a file. If the file already exists, its contents are overwritten.

### Usage/Formula

```bash
command > filename
```

### Examples

Save a list of files:

```bash
ls > files.txt
```

Save the current date:

```bash
date > date.txt
```

Save all usernames:

```bash
cut -d ':' -f 1 /etc/passwd > users.txt
```

## Append Output (>>)

### Definition
The >> operator appends the output of a command to the end of a file without overwriting its existing contents.

### Usage/Formula

```bash
command >> filename
```

### Examples

Append the current date:

```bash
date >> report.txt
```

Append the current working directory:

```bash
pwd >> report.txt
```

Append system information:

```bash
uname -a >> report.txt
```

## Summary

The grep, awk, and sed commands allow users to search, extract, and modify text. Pipes connect commands together, while output redirection and append operators allow users to save command output to files.
