# Chapters

## macOS Command Line Quick Start

### Book learning objectives

#### Find your  bearings:
    - Learn about the command line and it's terminology

    - Become familiar with the most common tool for accessing command line

    - Navigate the command line

#### Learn basic skills:
    - Create, delete and modify files and directories.

    - Run or stop programs and scripts.

    - Make your command-line environment work more efficiently.

#### Go beyond the Terminal Window
    - Integrate the command line and Mac's graphical interface
    - Use the command line to control another Mac

#### Earn your propeller beanie
    - Learn about users, groups, permissions and the infamous sudo command
    - Learn Advance Techniques such as piping and redirecting data, using grep search tool and adding logic to your shell scripts.
    - Go beyond what's built into macOS by downloading third-party command-line programs.
    - Find quicker and easier ways to perform common activities in Terminal.

## Understanding Basic Command-Line Concepts

The chapter starts with a brief history of the unix operating system and it's influence on the macOS.

We are also introduced to the terms Command-line, Shell & Terminal each is defined as follows.

Command-Line: A command-line interface is a method of giving instructions to a computer and getting results back. You type a command (a word/sequence of characters) and press Return or Enter. The computer then processes that command and displays the result. In most cases, all your input and output remains on the screen, scrolling up as more appears. Buy only one line - usually the last line of the text window, and usually designated by a blinking cursor - is the actual command line, the one where commands appear when you type them.

Shell: is a program that creates a user interface, enabling you to interact with a computer. In macOS, the Finder is a type of shell a graphical shell. For the purposes of the book, the author uses the term "shell" to refer only to programs that create a command-line interface.

macOS includes up to seven different shells. So you can choose from the from the following options:

- csh
- tcsh
- ksh
- bash
- zsh
- dash

Note these are all standard unix shells and are available in other unix/unix-like operating systems.

Terminal: A terminal is used to run the command-line interface. The terminal is in fact an emulator that simulates a terminal. When you run command within the terminal you are running a command line program in the shell, which in turn runs in terminal.

## What Are Commands, Arguments and Flags?

More terms which are cover in the chapter

Commands: Can be considered as the verbs of the command line (even though there similarities are far apart). When you enter a command, you tell the computer to execute a set of instructions.

An example of a command is the 
```bash
date
```

Arguments: These can be considered as nouns/direct objects. A example of this can be consider the word 'Eat' is a command but applied with the 'Eat quickly' the word quickly is the direct object or the argument in a command-line interface.

An command + a argument below.

```bash
touch file1.c
```

Flags: We can use adverbs when referring to flags. In English, you could say "Eat cereal quickly" or "Watch TV quietly". The adverbs don't tell you what to do, but instead how to do it. In CLI terms we can consider the following example:

```bash
ls -l
```

The ls (list) command is executed with the -l (long) flag.

Notes when using flags:

Consider the following examples.
```bash
ls -la 
```

```bash
ls -l -a 
```
Both are the same and will produce the same output. When using flags the - is required.

In most occasions the order when using a command is command flag(s) argument(s). Also note some commands aren't as flexible and will only take one flag or flags in a set order.

### Syntax

The mkdir (create directory) has the following info 

```bash
mkdir [-pv] [-m mode] directory-name ...
```

mkdir: The mkdir is the command itself. 

[-pv] : Anything in brackets is optional, and it's possible the flags can be run together.

[-m mode] : Another optional flag is -m is listed seperately since it requires you to use an argument. The mode is underlined so this is a variable.

directory-name: An argument which isn't optional. It's also underline meaning you will have to supply your own variable.

... : Lastly we have ellipsis, this means you can include more than one argument therefore create more than one directory at a time.

### Zsh became the new default shell

It took over from bash as the default shell. Bash is still available to use as of late 2026. There are many similarities between the two shells. 

In order to switch enter the name of the shell.

An important mention the shell that recovery mode uses is bash however the similarities make using bash less difficult.

## Get to Know (and Customize) Terminal.

### Learn the basics of Terminal

The location of the terminal app by default is /Applications/Utilities.

The Application window will provide some information such as your last login time as well as the terminal interface.

The second line is the actual command line.

#### Useful mouse actions in terminal.

You can select text to copy like in any other app.

You can drag a file/folder into the command line and it's full path will be added.

In the nano application you can use option + click to move the cursor to the desired location.

You can ⌘ + double click on a URL to open it in the default browser.

#### Change the Window's Attributes

You can look at the Shell options of themes via Shell > New Window and select any of the prebuilt profiles.

In order to change the default appearance permanently Terminal > Settings > General You can select and modify via the available options.

#### Change your Current shell

In order to find out the current shell your using enter 

```bash
echo $0
```

You can change the shell via entering the name of the shell.

You can also change the default via the following chsh command

```bash
chsh -s /bin/shell
```

Via Terminal:

This can also be done by Terminal > Settings > General

Via System Settings:
Settings > Users & Groups > Right Click on the profile picture > Advanced 

Note the changes only work when you open another session.

## Look Around

This chapter introduces common commands.

Such as:
    - pwd
    - ls common flags to be used are -l -a -h
    - du disk usage to get the size of a directory.
    - cd the argument cd - lets you go back to the last directory you was in.
    - cat, less, head, tail

To repeat a command you can use !! to repeat the last command or you can use the arrow keys to go through the commands.
Cancel a command is done through Ctrl - C or ⌘ - .

Spaces are special characters for the command line in order to use a space you can use My\ Folder or "My Folder".

Wildcards are useful:

* : is used means zero or more characters an example

cd D* after pressing enter it would either take you to the directory of that match or if there's more than one match then the command line will echo each folder option.

? :  means one character.

The chapter mentions the following commands such as locate and find however after some researching mdfind is the more popular approach.

#### In a Terminal Window

When you need info regarding a command you can use the man (manual) command.

man ls for example

Other ways to get assistance select Help from the terminal menu.

Right click on a command select man cmd

OR the following keystrokes will work when the cursor is to the right of the command

⌘ - Ctrl - ?

#### Clearing the screen 

you can use the clear command or Ctrl - L

in order for doing the same thing and not being able to see your previous commands you entered in the session you use ⌘ - K

### End a shell session

use the exit command.

### Work with Files and Directories

Create a file 

touch file1 ...

Create a directory 

mkdir apples ...

if you want to create a hierarchy of files you have the -p flag for example:

mkdir -p ~/Documents/fruit/citrus

### Copy a file or directory

Use the cp command to copy 

some examples of files being copied

cp file1 /Users/Shared
cp /Users/jk/Documents/file1 /Users/Shared
cp file1 ..
cp ../../file1 /Users/Shared

More than one copy can be done in through one cp call
cp file1 file2 file3 /Users/Shared

to avoid overwrites happening if you're concerned you can use the -i flag and if overwrites are possible you're informed if you want to proceed or not. 

In order to copy a directory you'll have to use -r as instructed via the man pages.

cp -r apples ~/Documents

Note

Avoid putting a slash at the end of the source directory when using
cp -r. That slash causes the command to copy every item within the
directory (but not the directory itself) to the destination. For exam-
ple, cp -r apples/ ~/Documents wouldn’t copy the apples directory to
your ~/Documents directory, but rather copies the contents of the
apples directory to your ~/Documents directory—probably not what
you want.
If you use tab completion with the cp command, be extra careful,
because tab completion adds trailing slashes automatically.

### Move or Rename a File or Directory

The mv (move) command is very similar in terms of the examples shown previously and the -i flag. You can also use it to rename files 

```bash
mv file.c file1.c
```

Deleting Files/Directory

rm file1 

rm file1 file2 ...

Bit dangerous to do

rm file* 

To delete an empty directory you can use the rmdir command

when deleting a folder with files you have to use the -r flag with rm.

#### Use Symbolic Links

A symbolic link can be seen as a pointer to a file or folder which can save you time on accessing the contents.

To create a symlink use the ln (link) command

syntax
```bash
ln -s source destination
```

example
```bash
ln -s Documents/project_ideas ~/Desktop
```

The destination can have a different name than the original.

~/Desktop/proj_ideas

The symlink is available to view in finder and the command line.