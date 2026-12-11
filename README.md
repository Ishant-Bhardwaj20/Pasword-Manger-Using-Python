#  Password Manager Using Python

##  Project Overview

**Password Manager** is a simple command-line-based Python application designed to help users securely store and retrieve their website passwords.
In today's digital world, people use multiple websites and online platforms, and remembering different passwords for every account can be difficult. This project provides a basic solution by allowing users to save website names along with their passwords in a local text file and retrieve them whenever needed.

The application also uses the **Pyperclip** library to automatically copy the retrieved password to the system clipboard, making it easier for users to paste their passwords wherever required.

This project was developed to practice Python programming concepts such as functions, file handling, loops, conditional statements, user input, and external libraries.

##  Features
 **Save Passwords:** Add and store website names along with their corresponding passwords.
 **Retrieve Passwords:** Search for a previously saved password using the website name.
 **Automatic Clipboard Copy:** Automatically copies the retrieved password to the clipboard using the Pyperclip library.
 **Local File Storage:** Stores password records in a local `passwords.txt` file.
 **Interactive Menu:** Provides a simple menu-driven interface for easy navigation.
 **Continuous Execution:** Allows users to perform multiple operations without restarting the program.
 **Exit Option:** Allows users to safely exit the application.

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|----|
| Python | Core programming language |
| Pyperclip | Copies retrieved passwords to the clipboard |
| OS | Imported for operating-system-related functionality |
| File Handling | Stores and retrieves password records |
| Functions | Organizes the application into reusable blocks |
## How Does the Project Work?

The application is divided into three main functions:
### 1. `save_password()`

- Takes the website name from the user.
- Takes the corresponding password.
- Opens `passwords.txt` in append mode (`"a"`).
- Saves the website and password together.
- Uses `<||>` as a separator between the two values.

### 2. `get_password()`
- Takes the website name as input.
- Opens `passwords.txt` in read mode (`"r"`).
- Iterates through the stored records using a `for` loop.
- Searches for the requested website.
- Extracts the corresponding password using `split()`.
- Copies the password to the clipboard using `pyperclip.copy()`.
- Displays an appropriate message if the website is not found.

### 3. `main()`
- Displays the application menu.
- Uses a `while` loop to keep the application running.
- Uses conditional statements (`if`, `elif`, and `else`) to process the user's choice.
- Calls the appropriate function based on the selected option.
- Terminates the program when the user selects option `3`.

##  Python Concepts Practiced :-
Through this project, I practiced and implemented the following Python concepts:
- Variables and Data Types
- User Input (`input()`)
- Functions and Function Calling
- File Handling (`open()`)
- File Modes (`"a"` and `"r"`)
- Reading and Writing Files
- String Formatting (f-strings)
- String Methods (`strip()` and `split()`)
- Conditional Statements (`if-elif-else`)
- Loops (`while` and `for`)
- Break Statement
- External Library Integration (`pyperclip`)
- Clipboard Operations

##  Security Limitations
This project is intended for Python learning and practice purposes. It is **not suitable for storing real or sensitive passwords** in its current form.
Currently, passwords are stored in plain text inside `passwords.txt`, which means anyone with access to the file can read them.
\
Additionally, this version does not include:
- Password encryption.
- Master password authentication.
- Secure access control.
- Protection against unauthorized file access.
Avoid using real account credentials with this version of the application.

 If you find this project useful, feel free to explore the repository and share your suggestions or feedback.

This is the Project  I made in the Jpurney of my Leanring data Analytics From scratch from A paid Course named as "Data Analytics Ai-Powered course by CodeWithHarry" So i first watched the videos of him and then I started Build it without watching the video again 
