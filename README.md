# Simple Key Logger
## Project Overview

This project is an educational keylogger demo designed to record keystrokes in a safe, ethical, and fully transparent environment.

The program demonstrates how keystrokes can be captured and logged to a file for learning purposes, without violating anyone’s privacy.

### Features

- Logs all keys pressed while the program is running

- Writes keystrokes to a file (keylog.txt)

- Visible console output for every key pressed

- User-controlled and stops when ESC key is pressed

Fully transparent: requires user consent and active execution

### Requirements

- Python 3.x

- pynput library

- Install pynput using pip:
```bash
pip install pynput
```
### Project Structure
```bash
ethical_keylogger/
│
├── keylogger_demo.py      # Main keylogger script
└── keylog.txt             # Output file (generated automatically)
```
### How to Run

1. Open a terminal or command prompt

2. Navigate to the project folder

3. Run the script:

    ```bash 
        python keylogger_demo.py
    ```

Start typing — each key will be displayed in the console and saved in keylog.txt.

Press ESC to stop the program.

### Example Output

keylog.txt content after typing “Hello World”:
```bash
    h
    e
    l
    l
    o
    [Key.space]
    w
    o
    r
    l
    d
```
## Ethical & Legal Considerations

Explicit user consent is required to run this program.

Do NOT use on another person’s computer without permission.

Using keyloggers without consent is illegal in most countries (CFAA, GDPR, etc.).

This project is strictly for educational purposes.

Always inform users and maintain transparency.

### Future Improvements

- Add timestamp logging for each keypress

- Add GUI interface to visualize keystrokes in real-time

- Integrate with educational reports on key frequency and typing patterns