Linux Commands and File System Navigation
Tasks:

1.	Log in to a Linux system (or Google Cloud Shell) and use man, pwd, ls, cd, mkdir, rmdir, touch, cp, mv, rm, cat, more, head and tail to navigate the file system and create, copy, move and delete files and directories.

Aim
To study and execute basic Linux commands to navigate the file system and perform operations such as creating, copying, moving, renaming, viewing, and deleting files and directories using Google Cloud Shell.

Linux Commands: Description, Syntax and Examples
1. man – Manual Command
Description: The man command stands for manual. It is used to display the documentation of Linux commands, including their syntax, options, and usage.

Syntax: man [command_name]

Example: man ls

Explanation: Displays the manual page of the ls command.

2. pwd – Print Working Directory
Description: The pwd command displays the complete path of the current working directory.

Syntax: pwd

Example: pwd

Sample Output:
/home/student
Explanation: Displays the current directory location.

3. ls – List Command
Description: The ls command is used to list the files and directories present in the current or specified directory.

Syntax: ls [options] [directory]

Examples:
ls
ls -l
ls -a
ls -lh

Command	Description
ls	Lists files and directories
ls -l	Displays detailed information
ls -a	Displays hidden files
ls -lh	Displays file sizes in readable format

4. cd – Change Directory
Description: The cd command is used to change the current working directory and navigate between directories.

Syntax: cd [directory_path]

Examples:
cd Documents
cd ..
cd ~
cd /

Command	Description
cd Documents	Moves into the Documents directory
cd ..	Moves to the parent directory
cd ~	Moves to the home directory
cd /	Moves to the root directory

5. mkdir – Make Directory
Description: The mkdir command is used to create a new directory in the Linux file system.

Syntax: mkdir [options] directory_name

Examples:
mkdir LinuxLab
mkdir -p College/CSE/Lab

Explanation: The first command creates a directory named LinuxLab. The second creates nested directories, including missing parent directories.

6. rmdir – Remove Directory
Description: The rmdir command is used to remove an empty directory from the Linux file system.

Syntax:rmdir [options] directory_name

Example:
mkdir Test
rmdir Test

Explanation: Creates a directory named Test and then removes it.
Note: rmdir removes only empty directories.

7. touch – Create Empty File
Description: The touch command is used to create an empty file if it does not exist or update the access and modification timestamps of an existing file.

Syntax:touch [options] filename

Examples:
touch file1.txt
touch file2.txt file3.txt
Explanation: Creates one or multiple empty files.

8. cp – Copy Command
Description: The cp command is used to copy files or directories from one location to another.

Syntax:cp [options] source destination

Examples:
cp file1.txt file2.txt
cp file1.txt Documents/
cp -r Folder1 Folder2

Explanation:
•	First command copies file1.txt to file2.txt.
•	Second command copies the file into the Documents directory.
•	Third command copies a directory recursively.

9. mv – Move Command
Description: The mv command is used to move files or directories from one location to another or rename them.

Syntax: mv [options] source destination

Examples:
mv file1.txt newfile.txt
mv newfile.txt Documents/

Explanation: The first command renames the file, and the second moves it to the Documents directory.

10. rm – Remove Command
Description: The rm command is used to delete files and directories from the Linux file system.

Syntax: rm [options] filename

Examples:
rm file1.txt
rm -i file2.txt
rm -r Folder1

Command	Description
rm file1.txt	Deletes a file
rm -i file2.txt	Asks for confirmation before deletion
rm -r Folder1	Deletes a directory and its contents recursively
Note: Deleted files are generally not moved to the Recycle Bin. Use rm carefully.

11. cat – Concatenate Command
Description: The cat command is used to display, combine, and create file contents.

Syntax: cat [options] filename

Examples:
cat file1.txt
cat file1.txt file2.txt
cat > file3.txt

Explanation:
•	First command displays the contents of file1.txt.
•	Second command displays the contents of both files.
•	Third command allows entering text into file3.txt. Press Ctrl+D to finish.

You can use \n to add multiple lines to a file in Linux. The \n represents a newline character.

Method 1: Using echo -e
The -e option enables the interpretation of escape characters such as \n.
echo -e "Line 1\nLine 2\nLine 3\nLine 4\nLine 5" > file1.txt
To display the file contents:
cat file1.txt

Output:
Line 1
Line 2
Line 3
Line 4
Line 5

Method 2: Using >> to append more lines
To add new lines without deleting the existing contents:
echo -e "Line 6\nLine 7\nLine 8" >> file1.txt

Method 3: Using cat
cat > file1.txt

Now type the contents directly:
Welcome to Linux
Operating Systems Lab
Learning Linux Commands
File System Navigation
Press Ctrl+D to save and finish.

To append additional content, use:
cat >> file1.txt

Method 4: Using printf
printf "Line 1\nLine 2\nLine 3\n" > file1.txt

Important Differences
Symbol / Option	Purpose
>	Writes content by overwriting existing contents.
>>	Appends content without deleting existing contents.
\n	Inserts a new line.
\t	Inserts a horizontal tab.
-e	Enables escape character interpretation in Bash's echo command.

Example for Practising head and tail
Create a file containing 15 lines:
echo -e "Line 1\nLine 2\nLine 3\nLine 4\nLine 5\nLine 6\nLine 7\nLine 8\nLine 9\nLine 10\nLine 11\nLine 12\nLine 13\nLine 14\nLine 15" > file1.txt

Now execute:
Command	Output
cat file1.txt	Displays all 15 lines
head file1.txt	Displays the first 10 lines
tail file1.txt	Displays the last 10 lines
head -n 3 file1.txt	Displays the first 3 lines
tail -n 3 file1.txt	Displays the last 3 lines
more file1.txt	Displays contents one screen at a time


12. more – Display File Page by Page
Description: The more command is used to display the contents of a text file one screen at a time.
Syntax: more [options] filename

Example:
more file1.txt

Explanation: Displays file contents page by page.

Controls:
•	Space – Next page
•	Enter – Next line
•	q – Quit

13. head – Display First Lines
Description: The head command is used to display the beginning of a file. By default, it displays the first 10 lines.

Syntax: head [options] filename

Examples:
head file1.txt
head -n 5 file1.txt
head -n 20 file1.txt
Explanation: Displays the first 10, 5, and 20 lines respectively.

14. tail – Display Last Lines"
Description: The tail command is used to display the ending lines of a file. By default, it displays the last 10 lines.

Syntax: tail [options] filename

Examples:
tail file1.txt
tail -n 5 file1.txt
tail -f file1.txt

Explanation:
•	First command displays the last 10 lines.
•	Second command displays the last 5 lines.
•	Third command continuously displays newly appended lines. Press Ctrl+C to stop.


Program: 
Execute the following commands one by one to complete the experiment.
# 1. Display current directory
pwd

# 2. List files
ls

# 3. Create directory
mkdir LinuxLab

# 4. Enter directory
cd LinuxLab

# 5. Create files
touch file1.txt file2.txt

# 6. Write text into file
echo "Welcome to Linux Lab" > file1.txt

# 7. Display file contents
cat file1.txt

# 8. Copy file
cp file1.txt file3.txt

# 9. Rename file
mv file3.txt newfile.txt

# 10. List files
ls

# 11. Display file using more
more newfile.txt

# 12. Display first lines
head newfile.txt

# 13. Display last lines
tail newfile.txt

# 14. Create another directory
mkdir Test

# 15. Remove empty directory
rmdir Test

# 16. Delete file
rm file2.txt

# 17. Return to parent directory
cd ..

# 18. Display manual
man ls

All 14 Commands

S.No.	Command	Main Purpose	Syntax
1	man	Displays the manual or help documentation of a command.	man [command_name]
2	pwd	Displays the path of the current working directory.	pwd
3	ls	Lists files and directories.	ls [options] [directory]
4	cd	Changes the current working directory.	cd [directory_path]
5	mkdir	Creates a new directory.	mkdir [options] directory_name
6	rmdir	Removes an empty directory.	rmdir [options] directory_name
7	touch	Creates an empty file or updates file timestamps.	touch [options] filename
8	cp	Copies files or directories from one location to another.	cp [options] source destination
9	mv	Moves or renames files and directories.	mv [options] source destination
10	rm	Deletes files or directories.	rm [options] filename
11	cat	Displays or combines the contents of files.	cat [options] filename
12	more	Displays file contents one screen at a time.	more [options] filename
13	head	Displays the first 10 lines of a file by default.	head [options] filename
14	tail	Displays the last 10 lines of a file by default.	tail [options] filename


Note: In the syntax, [options] represents optional command flags, while filename, source, destination, and directory name represent user-specified values.

Output:

 

 






















2.	Use miscellaneous commands (date, cal, who, whoami, echo, clear, history, wc, sort, grep, find) and redirect their output to files using >, >> and pipes.

Aim
To study and execute miscellaneous Linux commands (date, cal, who, whoami, echo, clear, history, wc, sort, grep, find) and redirect their output to files using >, >> and pipes (|).

Miscellaneous Linux Commands
S.No.	Command	Main Purpose	Syntax
1	date	Displays the current system date and time.	date [options]
2	cal	Displays the calendar of a month or year.	cal [month] [year]
3	who	Displays currently logged-in users.	who [options]
4	whoami	Displays the current effective username.	whoami
5	echo	Displays text or variable values.	echo [options] "text"
6	clear	Clears the terminal screen.	clear
7	history	Displays previously executed commands.	history [number]
8	wc	Counts lines, words, characters or bytes.	wc [options] filename
9	sort	Sorts the contents of a file.	sort [options] filename
10	grep	Searches for a specific pattern in a file.	grep [options] "pattern" filename
11	find	Searches for files and directories.	find path [expression]


1. date – Display Date and Time
Description: The date command displays the current system date and time in different formats.
Syntax:
date [options]
Examples:
Command	Description
date	Displays current date and time.
date "+%d-%m-%Y"	Displays date in DD-MM-YYYY format.
date "+%H:%M:%S"	Displays current time.
date "+%A"	Displays the day of the week.
date "+%B"	Displays the month name.
date "+%Y"	Displays the current year.
date "+%I:%M:%S %p"	Displays time in 12-hour format.

Sample Output:
Tue Nov 24 19:30:00 IST 2026

2. cal – Display Calendar
Description: The cal command displays the calendar of the current month, a specified month or an entire year.

Syntax:
cal [month] [year]
If the command is not available in Ubuntu, install it using:
sudo apt update
sudo apt install ncal

Examples:
Command	Description
cal	Displays the current month's calendar.
cal 11 2026	Displays November 2026 calendar.
cal 2026	Displays the complete 2026 calendar.
cal -3	Displays previous, current and next months.
cal -y	Displays the current year's calendar.

Sample Output:
    November 2026
Su Mo Tu We Th Fr Sa
 1  2  3  4  5  6  7
 8  9 10 11 12 13 14
15 16 17 18 19 20 21
22 23 24 25 26 27 28
29 30


3. who – Display Logged-in Users
Description: The who command displays information about currently logged-in users, including username, terminal name and login time.

Syntax:
who [options]

Examples:
Command	Description
who	Displays logged-in users.
who -H	Displays output with column headings.
who -q	Displays usernames and total user count.
who -b	Displays the last system boot time, if recorded.

Note: In Ubuntu WSL, the who command may display empty output because WSL terminal sessions may not be registered in traditional Linux login records. This is not an error.

4. whoami – Display Current Username
Description: The whoami command displays the username of the current effective user.

Syntax:
whoami

Example Output:
student

5. echo – Display Text
Description: The echo command is used to display text, messages and variable values on the terminal.
Syntax:
echo [options] "text"
Examples:
Command	Description
echo "Hello Students"	Displays a message.
echo -e "Hello\nStudents"	Displays text on separate lines.
echo -e "Name\tBranch"	Inserts a horizontal tab.
echo $HOME	Displays the home directory path.
echo $USER	Displays the username variable.
echo -n "Hello"	Displays text without a trailing newline.
echo $SHELL	Displays the configured login shell.

Example:
echo -e "Welcome to Linux\nOperating Systems Lab"

Output:
Welcome to Linux
Operating Systems Lab

6. clear – Clear Terminal Screen
Description: The clear command clears the terminal screen without deleting files or command history.

Syntax:
clear
Keyboard Shortcut: Ctrl + L in Bash.

7. history – Display Command History
Description: The history command displays the list of previously executed commands along with their command numbers.

Syntax:
history [number]

Examples:
Command	Description
history	Displays command history.
history 5	Displays the last 5 commands.
history 10	Displays the last 10 commands.
!!	Re-executes the previous command.
!5	Re-executes command number 5.

Sample Output:
1  pwd
2  ls
3  mkdir Session02
4  cd Session02
5  date
6  whoami
7  history

8. wc – Word Count
Description: The wc command counts the number of lines, words, characters and bytes present in a file.

Syntax:
wc [options] filename

Step 1: Create a sample file.
echo -e "Welcome to Linux\nOperating Systems Lab\nLearning Linux Commands" > file1.txt
Step 2: Display the file contents.
cat file1.txt

Output:
Welcome to Linux
Operating Systems Lab
Learning Linux Commands

Step 3: Execute the following commands.
Command	Description	Output
wc file1.txt	Displays lines, words and bytes.	3 9 63 file1.txt
wc -l file1.txt	Counts newline characters.	3 file1.txt
wc -w file1.txt	Counts words.	9 file1.txt
wc -c file1.txt	Counts bytes.	63 file1.txt
wc -m file1.txt	Counts characters.	63 file1.txt
wc -L file1.txt	Displays maximum line width.	23 file1.txt

9. sort – Sort File Contents

Description: The sort command arranges the lines of a file in alphabetical, numerical or reverse order.

Syntax:
sort [options] filename
Step 1: Create a sample file.
echo -e "Mango\nApple\nOrange\nBanana\nApple" > fruits.txt
Step 2: Execute the sorting commands.
Command	Description
sort fruits.txt	Sorts lines in ascending order.
sort -r fruits.txt	Sorts lines in descending order.
sort -u fruits.txt	Sorts and removes duplicate lines from output.
sort -f fruits.txt	Ignores uppercase and lowercase differences.
sort -n numbers.txt	Sorts numbers in ascending order.
sort -nr numbers.txt	Sorts numbers in descending order.

Original file: cat fruits.txt	Ascending order: sort fruits.txt

Mango
Apple
Orange
Banana
            Apple	Apple
Apple
Banana
Mango
Orange

Descending order: sort -r fruits.txt 	Remove duplicates: sort -u fruits.txt

Orange
Mango
Banana
Apple
            Apple	Apple
Banana
Mango
             Orange


Numerical Sorting Example:
echo -e "50\n10\n30\n20\n40" > numbers.txt
sort -n numbers.txt

Output:
10
20
30
40
50


10. grep – Search for a Pattern

Description: The grep command stands for Global Regular Expression Print. It searches for a specified pattern in a file and displays the matching lines.

Syntax:
grep [options] "pattern" filename

Step 1: Create a sample file.
echo -e "Ravi CSE\nPriya AIML\nRahul CSE\nAnjali ECE\nKiran AIML" > students.txt
Step 2: Execute the following commands.
Command	Description
grep "CSE" students.txt	Displays lines containing CSE.
grep -i "cse" students.txt	Performs case-insensitive searching.
grep -n "CSE" students.txt	Displays matching lines with line numbers.
grep -c "CSE" students.txt	Counts matching lines.
grep -v "CSE" students.txt	Displays non-matching lines.
grep -w "CSE" students.txt	Searches for complete words.
grep -o "CSE" students.txt	Displays only the matched text.


Example Outputs:
grep "CSE" students.txt	grep -n "CSE" students.txt
Ravi CSE
            Rahul CSE	1:Ravi CSE
            3:Rahul CSE

grep -c "CSE" students.txt	grep -v "CSE" students.txt
2	Priya AIML
Anjali ECE
           Kiran AIML

11. find – Search Files and Directories
Description: The find command searches for files and directories based on their name, type, size and other conditions.

Syntax:
find path [expression]

Examples:
Command	Description
find . -name "file1.txt"	Searches for a specific file.
find . -name "*.txt"	Searches for all names ending with .txt.
find . -type f	Searches for regular files.
find . -type d	Searches for directories.
find . -iname "FILE1.TXT"	Searches without case sensitivity.
find ~ -name "*.txt"	Searches for text files in the home directory.
find . -type f -size +1M	Searches for files larger than 1 MB (1 MiB).
find . -type f -empty	Searches for empty files.

Example:
find . -name "*.txt"

Sample Output:
./file1.txt
./fruits.txt
./numbers.txt
./students.txt


Complete Program:

# Create a directory for the practical session
cd ~
mkdir -p OSLab/Session02
cd OSLab/Session02

# Miscellaneous commands
date
cal
who
whoami
echo "Welcome to Operating Systems Lab"
clear
history

# Create sample files
echo -e "Welcome to Linux\nOperating Systems Lab\nLearning Linux Commands" > file1.txt

echo -e "Mango\nApple\nOrange\nBanana\nApple" > fruits.txt

echo -e "Ravi CSE\nPriya AIML\nRahul CSE\nAnjali ECE\nKiran AIML" > students.txt

# Word count
wc file1.txt
wc -l file1.txt
wc -w file1.txt
wc -c file1.txt

# Sorting
sort fruits.txt
sort -r fruits.txt
sort -u fruits.txt

# Searching patterns
grep "CSE" students.txt
grep -n "CSE" students.txt
grep -c "CSE" students.txt
grep -v "CSE" students.txt

# Searching files and directories
find . -name "*.txt"
find . -type f
find . -type d

# Output redirection
date > output.txt
whoami >> output.txt
pwd >> output.txt
cat output.txt

# Pipes
ls | wc -l
cat fruits.txt | sort
cat students.txt | grep "CSE"
grep "CSE" students.txt | wc -l

# Multiple pipes
cat fruits.txt | sort -u | head -n 3

# Pipes with output redirection
cat students.txt | grep "CSE" > cse_students.txt
cat cse_students.txt

# Pipes with append redirection
cat students.txt | grep "AIML" >> cse_students.txt
cat cse_students.txt


Result
Thus, miscellaneous Linux commands were studied, and output redirection and pipes were used to perform file processing, searching, sorting and system information operations using the Ubuntu terminal in VS Code.
