# Simple Command-Line Text Editor

A minimalist text editor written in Python that allows you to open, view, edit, and save text files directly from your command line.

---

## 🚀 Getting Started

### Prerequisites

You only need a working installation of **Python 3.x** on your system to run this script.

### Usage

1.  **Run the script** from your terminal:

    ```bash
    python text_editor.py
    ```

2.  The program will prompt you to **enter the file name** you wish to open or create:

    ```
    Enter the file name to open or create: my_document.txt
    ```

3.  **If the file exists**, its current content will be printed to the screen.
4.  **If the file does not exist**, an empty file with that name will be created.

5.  You will then be prompted to **enter your text**:

    ```
    Enter your text (type SAVE on a new line to save and exit):
    ```

6.  Type your desired content. When you are finished, type the word **SAVE** on a new, separate line and press Enter.

    ```
    This is line one.
    This is line two, which overwrites the previous content.
    SAVE
    ```

7.  The content will be saved, and you will see a confirmation message:

    ```
    my_document.txt saved.
    ```
---

## 💡 How It Works (Code Overview)

The script provides a simple workflow for file management:

* **`main()`**: Manages the core application logic, including getting the file name, checking if the file exists using `os.path.exists`, handling file operations, and catching `OSError` exceptions.
* **`read_file(filename)`**: Opens the specified file in read mode (`"r"`) and returns its entire content.
* **`write_file(filename, content)`**: Opens the specified file in write mode (`"w"`), which overwrites any existing content, and saves the new text.
* **`get_user_input()`**: Collects multi-line input from the user until the line `"SAVE"` is entered, and returns the collected lines as a single string.

---

## 🛠️ Error Handling

The editor includes basic error handling. If the script encounters an issue opening or writing to the specified file (e.g., due to permission errors or an invalid path), it will print a friendly error message:

**filename** could not be opened.
