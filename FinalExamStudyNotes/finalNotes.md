# CIS 106 Final Exam Study Notes

**Linux Fundamentals | Debian, Bash, Git and Markdown**

These notes explain command syntax and provide practical examples for the performance-based final exam. Run the examples in a practice directory rather than on important files.

## 1. Git and GitHub

### Clone a GitHub repository

Cloning downloads a repository, including its files and Git history, to your computer. On GitHub, open your repository, select **Code**, and copy its HTTPS or SSH URL. In the Debian terminal:

```bash
cd ~/Documents
git clone https://github.com/USERNAME/REPOSITORY.git
cd REPOSITORY
code .
```

Replace `USERNAME` and `REPOSITORY` with your actual GitHub details. `code .` opens the current directory in VS Code if its command-line launcher is installed. A private repository requires authentication; HTTPS uses a supported credential flow or personal access token rather than your GitHub account password.

### Common Git commands

| Command | Purpose |
|---|---|
| `git status` | View changed, staged and untracked files. |
| `git pull` | Bring remote changes into the current branch. |
| `git add finalNotes.md` | Stage one file (from its directory). |
| `git add .` | Stage changes under the current directory. |
| `git diff` | Inspect unstaged changes to tracked files. |
| `git diff --staged` | Inspect changes prepared for a commit. |
| `git commit -m "Add notes"` | Save staged changes locally with a message. |
| `git push` | Upload local commits to the remote branch. |
| `git log --oneline` | Show a compact commit history. |

### Create the assignment directory and push changes

From the root of your existing course repository:

```bash
git pull
mkdir -p FinalExamStudyNotes
touch FinalExamStudyNotes/finalNotes.md
```

Edit and save the Markdown file, export its PDF, and keep supporting images inside the assignment directory. Then, from the repository root:

```bash
git status
git add FinalExamStudyNotes/
git commit -m "Add final exam study notes"
git push
```

If Git has no upstream branch yet, use `git push -u origin HEAD`.

## 2. Markdown and PDF export

Markdown is plain text with formatting symbols. Use one main heading, meaningful subheadings, blank lines between paragraphs, and fenced code blocks for commands. Save the document with the `.md` extension.

### Markdown formatting examples

````markdown
# Main title
## Section heading
### Subheading

This is a paragraph with **bold** and *italic* text.
Use `ls -l` for inline code.

- First bullet
- Second bullet

1. First step
2. Second step

[Course website](https://cis106.com)
![AWK terminal output](images/awk-output.png)

| Command | Purpose |
| --- | --- |
| `pwd` | Show the current directory |

```bash
ls -l
pwd
```
````

The image syntax is `![alt text](relative/path.png)`. Alt text describes the image, and the path points to an image relative to the Markdown file. Store images in the `images/` directory and commit them with the notes so that GitHub can display them. Use descriptive filenames and match capitalization exactly.

### Convert a Markdown file to PDF in VS Code

1. Open your repository folder in VS Code and install **Markdown PDF** by yzane from Extensions (`Ctrl+Shift+X`).
2. Open `finalNotes.md` and save it. Press `Ctrl+Shift+V` to preview the Markdown and check the headings, code and images.
3. Right-click inside the Markdown editor and choose **Markdown PDF: Export (PDF)**. You can also search for that command in the Command Palette (`Ctrl+Shift+P`).
4. Open the generated `finalNotes.pdf` in the same directory. Check all pages and confirm that the images and code are readable.

The Markdown remains editable; the PDF is the fixed-layout version to submit. Keep both files in the assignment folder.

## 3. Linux filesystem, paths and compression

### Absolute and relative paths

An **absolute path** starts at the root directory `/` and identifies a location independently of the current directory. A **relative path** starts from the current working directory and does not begin with `/`.

| Symbol or location | Meaning |
|---|---|
| `/` | Root of the entire filesystem |
| `/home` | Usual parent directory for regular users' homes |
| `/home/student` | Example of an individual home directory |
| `~` or `$HOME` | Current user's home directory (shell expansion) |
| `.` | Current directory |
| `..` | Parent directory |

```bash
mkdir -p "$HOME/exam-practice"
cd "$HOME/exam-practice"
pwd                       # Display the current absolute path
mkdir -p notes
# Absolute path after $HOME expands (e.g. /home/student):
touch "$HOME/exam-practice/notes/absolute.txt"
# Relative path, starting from exam-practice:
touch notes/relative.txt
ls notes                  # List files inside notes
cd notes                  # Enter notes using a relative path
cd ..                     # Go to the parent directory
cd -                      # Return to the previous directory
```

Use absolute paths when the working directory may vary, such as in scripts. Use relative paths when files are near your current location or when you want a portable project structure.

Each terminal window has its own working directory. Run `pwd` in each window before moving or copying files. In GNOME Terminal, `Ctrl+Shift+T` opens a new tab.

### Compress a directory into a ZIP archive

Install ZIP tools if needed: `sudo apt install zip unzip` (run `sudo apt update` first if package lists are outdated).

```bash
cd "$HOME"
zip -r exam-practice.zip exam-practice/  # Include subdirectories
unzip -l exam-practice.zip               # List archive contents
unzip exam-practice.zip -d restored      # Extract into restored/
```

The syntax is `zip -r archive.zip directory/`. The `-r` option includes the directory's contents recursively. ZIP does not remove the original directory. In GNOME Files, you can also right-click a folder, choose the compression option, and select ZIP format if available.

## 4. Manual pages, searching and redirection

### Read and search manual pages

`man` displays documentation about commands, including their usage, options, descriptions and sometimes examples.

```bash
man ls                    # Read the ls manual page
man 1 printf              # Read printf in section 1 (commands)
man -k copy               # Search manual names/descriptions for copy
man ls | grep -in -- 'recursive'  # Search text; show line numbers
```

In the usual `less` manual-page viewer, type `/recursive` and press Enter to search forward, or `?recursive` to search backward. Press `n` to repeat in the same direction, `N` for the opposite direction, and `q` to quit. Use Space to move a page down and `b` to move a page up. If a manual contains formatting artifacts when piped, try `man ls | col -b | grep -i recursive` (requires `col`).

### Redirect output and use pipes

Normally, standard output (stdout) goes to the terminal. Redirection changes where it goes; pipes connect stdout of one command to stdin of another.

| Operator | Meaning | Example |
|---|---|---|
| `>` | Create or overwrite a file | `ls > files.txt` |
| `>>` | Create or append to a file | `date >> files.txt` |
| `\|` | Pipe output to another command | `ls \| head -n 3` |
| `2>` | Redirect standard error | `ls missing 2> errors.txt` |

```bash
echo "Linux exam notes" > notes.txt  # Create a file with text
echo "Practice daily" >> notes.txt   # Append without overwriting
pwd >> notes.txt                     # Append command output
cat notes.txt                        # Verify the contents
ls -1 | grep '\.txt$'                # Display only .txt names
cat notes.txt | wc -l                # Count lines in the file
ls -1 | sort | head -n 5             # Sort, then show five names
```

Use `>` for a fresh report and `>>` for a growing log. Be careful: `>` truncates an existing file before the command runs. Use a pipe when the next command should process the previous command's output instead of storing it in an intermediate file. A normal pipe carries stdout, not stderr. Many commands can read files directly, so `wc -l notes.txt` is also valid.

## 5. Wildcards, brace expansion and shell scripts

### Wildcards (globbing)

The Bash shell expands wildcard patterns into matching filenames before running a command. `*` matches zero or more characters, `?` matches one character, and `[abc]` matches one of the listed characters. Hidden files are not matched by `*` by default.

```bash
mkdir -p ~/exam-practice/globs
cd ~/exam-practice/globs
mkdir -p backup archive
touch report1.txt report2.txt photo1.jpg photo2.jpg
ls *.txt                    # Preview matching files
cp *.txt backup/            # Copy all matching text files
mv photo?.jpg archive/      # Move single-character photo names
cp report[12].txt backup/   # Copy report1.txt and report2.txt
```

Do not quote the wildcard itself when you want shell expansion. When no file matches, Bash normally leaves the pattern unchanged, which can cause an error in `cp` or `mv`. Preview matches first.

### Brace expansion

Brace expansion generates a list of strings, even if the files or directories do not yet exist. Commas separate alternatives; ranges generate sequences.

```bash
mkdir -p project/{docs,images,scripts}
mkdir -p course/week{1..3}/{notes,labs}
touch project/docs/{intro,summary}.md
```

The second command creates `notes` and `labs` directories under `course/week1`, `course/week2` and `course/week3`. Use `-p` to create missing parents. Do not put spaces inside the braces unless deliberately creating names with spaces.

### Create and run a Hello World script

Create a file named `hello.sh` in VS Code or a text editor containing:

```bash
#!/bin/bash
# Print a greeting to the terminal.
echo "Hello, world!"
```

Save it, then execute it from its directory:

```bash
chmod +x hello.sh           # Add execute permission
./hello.sh                  # Execute the script directly
bash hello.sh               # Alternative: run through Bash
```

The first line is the **shebang**. It identifies the interpreter. Lines starting with `#` after it are comments. The output is `Hello, world!`.

## 6. Shell variables and practice files

### Use variables in a shell script

A variable stores a value under a name. Assign it with `name=value` (no spaces around `=`), and access its value with `$name` or `${name}`. Double quotes preserve spaces while allowing expansion; single quotes prevent expansion.

```bash
#!/bin/bash
student="Alex"
course="CIS 106"
count=3
echo "Hello, ${student}! Welcome to $course."
echo "Next exercise: $((count + 1))"
echo "Home: $HOME"
echo "User: $USER"
echo "Current directory: $PWD"
printf 'Course:\t%s\n' "$course"
```

`student`, `course` and `count` are user-defined shell variables. `HOME`, `USER` and `PWD` are normally supplied by the shell environment. `OLDPWD` stores the previous working directory after a directory change. `export course` makes the variable available to child processes. `$(pwd)` is command substitution; `$((count + 1))` performs arithmetic.

### Set up sample files for the command reference

Run the following commands once in a new practice folder. The next sections use these files; rerun this setup if a file has been moved or changed. The `>` operators overwrite only the named practice files.

```bash
mkdir -p "$HOME/exam-practice/commands"
cd "$HOME/exam-practice/commands"
mkdir -p backup archive
printf 'Alice,IT,85\nBob,Math,92\nCara,IT,78\n' > grades.csv
printf 'Linux\nBash\nGit\nlinux\nMarkdown\n' > topics.txt
printf 'First line\nSecond line\nThird line\n' > notes.txt
printf 'Debian\nLinux\n' > systems.txt
printf '85\n92\n78\n' > scores.txt
```

`printf` writes the given text with `\n` representing a new line. `grades.csv` contains three fields per record: name, department and score, with no header.

**Example convention:** Every command below is followed by a comment explaining its purpose. Type the command without the comment, or paste the entire line into Bash. File-changing examples operate on the practice data, not system files.

## 7. Command reference: awk and cut

### awk

**Definition:** A text-processing language that reads input records (normally lines), splits them into fields, and applies patterns and actions. Useful for selecting columns, filtering rows and calculations.

**Syntax:** `awk [options] 'pattern { action }' file`

`-F` sets the input field separator. `$1` is the first field, `$2` the second, `$0` the whole record, and `NR` the record number. The default separator is whitespace.

```bash
awk -F, '{print $1, $3}' grades.csv  # Print names and scores
awk -F, '$3 >= 85 {print $1}' grades.csv  # Names scoring 85+
awk -F, '{s += $3} END {print s/NR}' grades.csv  # Average score
```

The first command prints two fields separated by a space. The second prints Alice and Bob because their scores meet the condition. The third accumulates scores and divides by the record count, producing 85.

![Actual awk command output](images/awk-output.png)

*Figure 1. Terminal transcript from running the examples on the sample data.*

### cut

**Definition:** Extracts selected fields, character positions or bytes from each input line.

**Syntax:** `cut [options] file`

`-d` chooses a single-character delimiter, `-f` selects fields, and `-c` selects character positions. Unlike `awk`, `cut` is best for straightforward column extraction.

```bash
cut -d, -f1 grades.csv      # Extract the first comma-separated field
cut -d, -f1,3 grades.csv    # Extract the first and third fields
cut -c1-3 topics.txt        # Extract the first three characters
```

The first example returns the student names. The second returns names and scores, retaining the comma delimiter. The third returns the first three characters of each topic.

![Actual cut command output](images/cut-output.png)

*Figure 2. Terminal transcript from running the cut examples.*

## 8. Command reference: cat, cp and grep

### cat

**Definition:** Reads files and writes their contents to standard output. Can concatenate multiple files.

**Syntax:** `cat [options] [file ...]`

```bash
cat notes.txt                         # Display the contents of notes.txt
cat -n notes.txt                      # Display with numbered lines
cat notes.txt systems.txt > combined.txt  # Join files into a new file
```

The third command combines the files in the specified order without changing the originals. Avoid redirecting output to an input filename.

### cp

**Definition:** Copies files and directories to another name or location; originals remain in place.

**Syntax:** `cp [options] source destination` or `cp [options] sources... directory/`

```bash
cp notes.txt backup/                  # Copy into an existing directory
cp -i topics.txt topics-copy.txt      # Ask before overwriting an existing file
cp -r backup/ archive/                # Recursively copy backup into archive
```

Use `-r` for directories. Use `-i` to reduce the risk of accidentally overwriting a destination file. When copying multiple sources, the destination must be an existing directory.

### grep

**Definition:** Searches input lines for a pattern and prints matching lines by default. It supports regular expressions, not shell wildcard syntax.

**Syntax:** `grep [options] 'pattern' [file ...]`

```bash
grep -i 'linux' topics.txt            # Match Linux and linux (ignore case)
grep -n '^Bash' topics.txt            # Find lines starting with Bash; show line number
grep -v ',IT,' grades.csv             # Print records not in the IT department
```

The third example returns `Bob,Math,92`. In a regular expression, `^` anchors the start of a line and `$` anchors the end. Use `grep -F` when the pattern should be treated as literal text instead of a regular expression.

## 9. Command reference: head, ls and man

### head

**Definition:** Displays the beginning of a file or standard input. By default it prints ten lines.

**Syntax:** `head [options] [file ...]`

```bash
head topics.txt                  # Display up to the first ten lines
head -n 2 grades.csv             # Display the first two records
head -c 5 topics.txt             # Display the first five bytes (Linux)
```

Use `-n` for a specific number of lines and `-c` for bytes. For example, `head -n 2 grades.csv` returns Alice's and Bob's records.

### ls

**Definition:** Lists directory contents or information about named files.

**Syntax:** `ls [options] [file or directory ...]`

```bash
ls -a                            # Include hidden names (starting with .)
ls -lh                           # Long format with human-readable sizes
ls -lt                           # Long format, newest modified files first
```

`-l` shows permissions, ownership, size and modification time. `-a` includes `.` and `..` as well as hidden entries. `ls -ld backup` displays information about the directory itself rather than its contents.

### man

**Definition:** Displays the manual page for a command or other documented topic.

**Syntax:** `man [section] name` or `man -k keyword`

```bash
man cp                           # Open the manual for cp
man 5 passwd                     # Read the passwd file-format documentation
man -k directory                 # Search manual names and short descriptions
```

Section 1 covers user commands, and section 5 covers file formats. Use `/pattern` to find words in the viewer and `q` to exit. `man -k` may require an up-to-date manual database. See Section 4 for more search shortcuts.

## 10. Command reference: mkdir, mv and tac

### mkdir

**Definition:** Creates new directories.

**Syntax:** `mkdir [options] directory ...`

```bash
mkdir drafts                     # Create a directory named drafts
mkdir -p project/docs/images     # Create nested directories and parents
mkdir -p class/{notes,labs}       # Create two subdirectories in class
```

The `-p` option makes missing parent directories and does not report an error if the specified directories already exist. Plain `mkdir drafts` will report an error if `drafts` already exists.

### mv

**Definition:** Moves files or directories to a new location, or renames them. The original path no longer exists after a successful move.

**Syntax:** `mv [options] source destination` or `mv [options] sources... directory/`

```bash
touch old.txt draft1.txt draft2.txt  # Prepare disposable example files
mv old.txt new.txt                # Rename old.txt to new.txt
mv -i new.txt archive/            # Move into archive; prompt on overwrite
mv draft*.txt backup/             # Move all matching draft text files
```

The `touch` command prepares files and is not an `mv` example. Use `-i` to prevent unintentional overwrites and verify wildcard matches with `ls` before moving them.

### tac

**Definition:** Prints a file's lines in reverse order, unlike `cat`, which preserves line order. It reverses records, not individual characters.

**Syntax:** `tac [options] [file ...]`

```bash
tac notes.txt                    # Print Third, Second, then First line
tac topics.txt | head -n 2       # Display the last two lines in reverse order
tac notes.txt > reversed.txt     # Save the reversed lines in a new file
```

For the second example, the output starts with `Markdown`, followed by `linux`. The original files are not modified.

## 11. Command reference: tail, touch and tr

### tail

**Definition:** Displays the end of a file or standard input. By default it prints the last ten lines.

**Syntax:** `tail [options] [file ...]`

```bash
tail grades.csv                  # Display up to the last ten lines
tail -n 2 topics.txt             # Display the last two topics
tail -f notes.txt                # Follow new lines appended to the file
```

`tail -f` is useful for watching logs in real time. While it runs, append a line from another terminal using `echo "New line" >> notes.txt` in the same practice directory. Press `Ctrl+C` to stop following.

### touch

**Definition:** Updates file timestamps. If a named file does not exist, it creates an empty file by default.

**Syntax:** `touch [options] file ...`

```bash
touch todo.txt                   # Create an empty file if it does not exist
touch -m notes.txt               # Update only the modification timestamp
touch file{1..3}.txt              # Create or update three files using braces
```

Unlike `>`, `touch` does not erase existing file content. `-m` changes the modification timestamp only; `-a` changes the access timestamp only.

### tr

**Definition:** Translates, deletes or squeezes repeated characters from standard input; it does not accept an input filename as a normal argument.

**Syntax:** `tr [options] set1 [set2]`

```bash
tr '[:lower:]' '[:upper:]' < topics.txt  # Convert lowercase to uppercase
tr -d ',' < grades.csv                  # Delete comma characters
printf 'a   b\n' | tr -s ' '             # Squeeze repeated spaces into one
```

The `<` operator feeds a file into stdin. The first command displays uppercase text, the second removes commas, and the third prints `a b`. Add `> output.txt` to save the result to a separate file.

## 12. Command reference: tree, paste and sort

### tree

**Definition:** Displays a directory hierarchy in a tree-like format.

**Syntax:** `tree [options] [directory ...]`

Install if needed: `sudo apt install tree`.

```bash
tree .                           # Display the current directory hierarchy
tree -d .                        # Show directories only
tree -L 2 ~/exam-practice        # Limit display to two levels
```

`tree` helps verify nested directory structures after using `mkdir -p` and brace expansion.

### paste (additional study guide command)

**Definition:** Merges corresponding lines from files side by side. The default separator is a tab.

**Syntax:** `paste [options] file ...`

```bash
cut -d, -f1 grades.csv > names.txt  # Prepare matching name records
paste names.txt scores.txt        # Join names and scores with tabs
paste -d, names.txt scores.txt     # Use commas instead of tabs
paste -s -d, scores.txt            # Join all score lines into one row
```

Unlike `cat`, which joins files vertically, `paste` joins lines horizontally unless serial mode (`-s`) is selected.

### sort (additional study guide command)

**Definition:** Sorts lines of text; it writes the sorted result to stdout unless directed to a file.

**Syntax:** `sort [options] [file ...]`

```bash
sort topics.txt                   # Sort alphabetically using the current locale
sort -n scores.txt                # Sort numbers from smallest to largest
sort -t, -k3,3nr grades.csv       # Sort by the third field, numeric descending
```

The last command returns Bob, Alice, then Cara. The `-t,` option sets a comma field separator and `-k3,3nr` selects field 3 only, with numeric reverse sorting. Use `sort -u` to remove duplicate sorted lines.

## 13. Practice checklist and references

### Exam practice

- Clone a practice repository, create a Markdown document with an image, export a PDF, commit and push it.
- Create a directory hierarchy using `mkdir -p` and braces; verify it with `tree`.
- Make a ZIP archive, list its contents and extract it to a new directory.
- Use relative and absolute paths to create files, and use `pwd` to verify your location.
- Find an option in a manual page using `/` and use `grep` to filter text.
- Build a pipeline that filters, sorts and limits output, then save it with redirection.
- Write a Bash script that uses your own variables and environment variables. Run it directly and with `bash`.
- Recreate the `awk` and `cut` examples and predict the output before running them.

### Quick troubleshooting

| Symptom | What to check |
|---|---|
| File not found | Run `pwd` and `ls`; check the path and capitalization. |
| Permission denied | Check permissions with `ls -l`; use `chmod +x` for your script. |
| Command not found | Check spelling; install the required package if missing. |
| Git identity not configured | Run `git config --global user.name "Your Name"` and `git config --global user.email "you@example.com"`. |
| Git says nothing to commit | Save the Markdown file; inspect `git status`. |
| Image missing on GitHub | Check the relative path and commit the actual image. |
| Unexpected wildcard match | Preview the pattern with `ls` before changing files. |

### Course references

- [CIS 106 Final Exam Study Guide](https://cis106.com/final_exam/final_exam/)
- [CIS 106 Week Report 5](https://cis106.com/week_report/wr5/)
- [CIS 106 Lab 1: Learning Markdown](https://cis106.com/labs/lab1/)

Use the course guide to check the exam rules. The final is performance-based, and the guide permits personal study notes but prohibits consulting labs or internet resources during the exam. Practice in the Debian VM before the exam. The terminal images in this document are rendered from actual command output on the included practice data; they are not screenshots of a student's Debian VM.
