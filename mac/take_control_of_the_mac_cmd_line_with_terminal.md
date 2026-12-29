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
