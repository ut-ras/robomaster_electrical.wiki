# Context
While KiCAD has a nice GUI to use, many applications are based upon CLI's (command-line interfaces). These applications are interacted with purely through text commands, with all inputs and outputs being text, which gives them more efficiency and automatability at the expense of intution.

Git, our collaboration tool, is natively a CLI application, so its GUI often doesn't meet our needs. Many other applications that ECE/CS majors use are also based upon CLIs, so learning to use one early on is very important.

For this reason I _require_ that all members learn to use Git with Bash, the most common CLI, as a basic skill. This tutorial will show everything from Git Bash which is installed alongside the Windows version of Git, however everything will be the same in the Mac and Linux terminals.

# Starting
Open your terminal application. If on Windows, use Git Bash since it's packaged alongside git. For macOS and Linux, use the Terminal application. 

Windows users:\
You can open Git Bash directly from the file explorer using the "Open GIT Bash here" option after right-clicking.

![openWithGitBash](https://github.com/user-attachments/assets/f3cad28a-2b76-43a4-9601-18eba59a2193)

# What am I seeing?
![image](https://github.com/user-attachments/assets/51c4f313-b940-4d5a-90c3-cbd1a83577fa)

The green text is your device and username.

The yellow `~` is your *working directory*, the "~" specifically being shorthand for the "home" directory, which changes depending on your user. This will change to other file paths as you change directories.

The `$` is the line you can type a command or option on. If it isn't there, your computer is probably busy with a previous command.

# Basic Commands
## `pwd` - Print working directory

This prints out your working directory, also given in the yellow text.

![pwd](https://github.com/user-attachments/assets/1dde83bb-b437-4b0d-ace8-688a0f5983d9)

## `ls <path> <-modifiers>` - List

Will list sub-directories and files in the given path, which is the working directory by default.\
Adding `-l`or `-a` will add details or show hidden files respectively.

![ls](https://github.com/user-attachments/assets/ce0bb829-5850-43d8-b76c-5db952288f5a)

## `cd <path>` - Change directory

Any file path you type is relative to your current one, unless starting with a '/' to indicate an absolute file path.\
Assuming you installed KiCAD with default configurations, `cd ~/Documents/Kicad/9.0/projects` will bring you to your KiCAD projects folder.

> A `..` means one directory above

> Double tap tab to have it list options if you're lost

![cd](https://github.com/user-attachments/assets/55eab468-a099-45a4-884c-a9cb3951538d)

## `touch <file.ext>` - Create blank file

Typing out multiple names will create multiple files.

![touch](https://github.com/user-attachments/assets/a4abe45a-a36b-4f0e-91b3-a188cdb815d4)

## `mkdir <dirName>` - Create directory

Creates a directory.

![mkdir](https://github.com/user-attachments/assets/eed834a4-0478-43cb-87c5-054585a8e303)

## `mv <source> <destination>`

Moves a directory or file. Can also be used to rename a file by doing `mv <old.ext> <new.ext>`

![mv](https://github.com/user-attachments/assets/fb9263e3-6788-4536-b617-1418847df653)

## `cp <source> <destination>`

Works the same as `mv`, except copies the file/directory.
> A `.` means current directory

![cp](https://github.com/user-attachments/assets/eece8f85-4bd4-40f3-b637-d1213b130ea6)

## `rm <fileName>` Remove a file

This is a **VERY dangerous** command as it instantly deletes the file with no recovery. Make sure you are deleting exactly what you want.
> Delete a directory and *everything in it* with `rm -r <path/dir>`. Using `rm -rf` with the extra f will force remove everything.

![rm](https://github.com/user-attachments/assets/c6896d87-3534-4357-a596-3e04bfcc9bb5)

# Tips
- Everything is case-sensitive, and spaces do matter as they break up arguments/modifiers
- Normal key commands like `Ctrl + C` and `Ctrl + V` **don't** have the same functions as they normally do, use right click instead
- Hit tab to autocomplete as you type a file name or path. Double tap to list the available options in your working directory\
   If it doesn't work, there may be multiple options with what you've typed, or you typed something wrong
- Use the up and down arrows to view past commands
- `Ctrl + R` will let you search past commands with what you type
- `Ctrl + L` will clear out the terminal window
- `Ctrl + A` will move your cursor to the beginning of your command
- `Ctrl + E` will move your cursor to the end of your command

This tutorial is just a start, there is much you can do with Bash scripting.\
I encourage you to use AI tools to help learn about Bash, they generally handle scripting problems and questions well.

# Next Steps
After playing around with these commands to get a feel for them, please move on to the [Git Usage page](https://github.com/ut-ras/robomaster_electrical/wiki/Git-Usage)