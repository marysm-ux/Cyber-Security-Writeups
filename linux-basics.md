# Linux Command Line Basics

## 🎯 Objective
To learn fundamental Linux navigation, file manipulation, and security-critical permission commands.

## 💻 Core Commands
*   **`pwd`**: Prints the current working directory (shows where you are in the filesystem).
*   **`ls`**: Lists the files and directories in the current location.
*   **`cd`**: Changes the current directory to another folder.
*   **`mkdir`**: Creates a new, empty directory.
*   **`touch`**: Creates a new, empty file (or updates the timestamp of an existing file).
*   **`cat`**: Displays the contents of a file on the screen.
*   **`cp`**: Copies a file or directory from one location to another.
*   **`mv`**: Moves or renames a file or directory.
*   **`rm`**: Removes (deletes) a file or directory.
*   **`chmod`**: Changes the access permissions (read, write, execute) of a file or directory.

## 🔐 Understanding `chmod 755 file`
*   The command `chmod 755 file` sets the permissions so the **owner** has read, write, and execute (7), while the **group** and **others** have read and execute (5) only.
*   In security terms, this means the file can be run/executed by anyone, but only the owner can modify it—a common setting for scripts and web directories to prevent unauthorized changes.

## 📝 Key Takeaways
*   Mastering the command line is essential in cybersecurity because most servers are headless (no GUI) and rely on SSH and terminal commands for administration.
*   Misconfigured permissions (like using `chmod 777` carelessly) are a major security risk, as they allow anyone to modify and execute critical files.
