# Notes 9 - Handling Text Files Part 2

## 1. The grep Command

### Definition
The `grep` command is used to search for lines that match a specific pattern in a text file.

### Usage/Formula

```bash
grep [options] "pattern" filename
```

### Examples

- Search for the word root:

```bash
grep "root" /etc/passwd
```

- Search without case sensitivity:

```bash
grep -i "Honda" cars.csv
```

- Display lines that do not contain SUCCESS:

```bash
grep -v "SUCCESS" access.log
```

## 2. The awk Command

### Definition
The `awk` command is used to process text files, extract fields, and format output.

### Usage/Formula

```bash
awk [options] 'pattern {action}' filename
```

### Examples

- Display all usernames:

```bash
awk -F ':' '{print $1}' /etc/passwd
```

- Display usernames and login shells:

```bash
awk -F ':' '{print $1, $7}' /etc/passwd
```

- Display usernames and home directories:

```bash
awk -F ':' '{print $1, $6}' /etc/passwd
```

## 3. The sed Command

### Definition
The `sed` command is a stream editor used to search, replace, delete, and modify text.

### Usage/Formula

```bash
sed [options] 'command' filename
```

### Examples

- Replace semicolons with commas:

```bash
sed 's/;/,/g' cars.csv
```

- Replace every occurrence of Honda followed by a space with Honda_:

```bash
sed 's/Honda /Honda_/g' cars.csv
```

- Delete the first line from the displayed output:

```bash
sed '1d' cars.csv
```

## 4. The Pipe (|)

### Definition
The pipe `|` sends the standard output of one command to the standard input of another command.

### Usage/Formula

```bash
command1 | command2
```

### Examples

- Count directories in the home directory:

```bash
ls -lA ~ | grep '^d' | wc -l
```

- Display the first five usernames:

```bash
cut -d ':' -f 1 /etc/passwd | head -n 5
```

- Count successful events in a log file:

```bash
grep "SUCCESS" access.log | wc -l
```

## 5. Output Redirection (>)

### Definition
The `>` operator saves the output of a command to a file. If the file already exists, its contents are overwritten.

### Usage/Formula

```bash
command > filename
```

### Examples

- Save a list of files:

```bash
ls -A ~ > files.txt
```

- Save the current date:

```bash
date > date.txt
```

- Save the header of a CSV file:

```bash
head -n 1 cars.csv > honda1.csv
```

## 6. Appending Output (>>)

### Definition
The `>>` operator adds the output of a command to the end of a file without overwriting existing contents.

### Usage/Formula

```bash
command >> filename
```

### Examples

- Append text to a report:

```bash
echo "Total number of files" >> file_report.txt
```

- Append the current date:

```bash
date >> file_report.txt
```

- Append Honda cars to a CSV file:

```bash
grep -i "Honda" cars.csv >> honda1.csv
```

## Summary

The grep, awk, and sed commands help users search, extract, format, and modify text in Linux. Pipes allow commands to work together. Output redirection and append operators allow users to save command output into files efficiently.
