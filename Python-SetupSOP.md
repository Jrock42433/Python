# Python — Setup, Learning, & Projects SOP
**Version:** 1.0
**Platform:** Windows 10/11
**Python Version:** 3.12.x

---

## Table of Contents
1. [Installation](#1-installation)
2. [Python 101 — Core Concepts](#2-python-101--core-concepts)
3. [Project 1 — Password Generator](#3-project-1--password-generator)
4. [Project 2 — Windows Event Log Parser](#4-project-2--windows-event-log-parser)
5. [Useful Libraries to Know](#5-useful-libraries-to-know)
6. [Quick Reference Cheat Sheet](#6-quick-reference-cheat-sheet)

---

## 1. Installation

### Step 1 — Download Python
Go to [python.org/downloads](https://www.python.org/downloads/) and grab the latest **Windows installer (64-bit)**.

Or install via winget:
```powershell
winget install Python.Python.3.12
```

### Step 2 — Verify Installation
Close and reopen your terminal, then:
```cmd
python --version
pip --version
```
Both should return version numbers. If `python` isn't found, make sure **"Add Python to PATH"** was checked during install.

### Step 3 — Install a Code Editor
**VS Code** is the recommended editor for Python:
```powershell
winget install Microsoft.VisualStudioCode
```
Then install the Python extension inside VS Code (`Ctrl+Shift+X` → search "Python" → Install).

### Step 4 — Create a Virtual Environment (Best Practice)
A virtual environment keeps your project's packages separate from the system Python. Always use one.

```cmd
# Navigate to your project folder
cd C:\Users\YourName\Projects\my-project

# Create the virtual environment
python -m venv venv

# Activate it
venv\Scripts\activate

# Your prompt will show (venv) when active
# Install packages while active
pip install requests

# Deactivate when done
deactivate
```

### Step 5 — Your First Script
Create a file called `hello.py`:
```python
print("Hello, World!")
```
Run it:
```cmd
python hello.py
```

---

## 2. Python 101 — Core Concepts

This section walks through the fundamentals you need to actually write useful scripts. Read through it, then try the projects in sections 3 and 4.

---

### Variables & Data Types
Python figures out the type automatically — no need to declare it.

```python
name = "Justin"          # str (text)
age = 25                 # int (whole number)
gpa = 3.8                # float (decimal)
is_admin = True          # bool (True or False)
nothing = None           # NoneType (absence of a value)

# Check the type of anything
print(type(name))        # <class 'str'>
```

**String tricks:**
```python
first = "Justin"
last = "Rock"

# f-strings are the cleanest way to build strings
full = f"Hello, {first} {last}!"
print(full)              # Hello, Justin Rock!

# Useful string methods
print("hello".upper())   # HELLO
print("  trim me  ".strip())  # trim me
print("a,b,c".split(","))     # ['a', 'b', 'c']
```

---

### Lists, Dicts, and Tuples
These are the containers you'll use constantly.

```python
# LIST — ordered, changeable, allows duplicates
fruits = ["apple", "banana", "cherry"]
fruits.append("mango")       # add to end
fruits.remove("banana")      # remove by value
print(fruits[0])             # apple (0-indexed)
print(len(fruits))           # 3

# DICT — key:value pairs, like a lookup table
user = {
    "name": "Justin",
    "age": 25,
    "admin": True
}
print(user["name"])          # Justin
user["email"] = "j@test.com" # add new key
print(user.get("phone", "N/A"))  # N/A (safe default)

# Looping through a dict
for key, value in user.items():
    print(f"{key}: {value}")

# TUPLE — ordered, NOT changeable (good for fixed data)
coordinates = (40.7128, -74.0060)
lat, lon = coordinates       # unpack
```

---

### If / Else
```python
age = 20

if age >= 21:
    print("Can buy alcohol")
elif age >= 18:
    print("Adult, but no alcohol")
else:
    print("Minor")

# One-liner (ternary)
status = "admin" if age > 18 else "guest"
```

---

### Loops
```python
# FOR loop — iterate over a list
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)

# Range — repeat N times
for i in range(5):       # 0, 1, 2, 3, 4
    print(i)

for i in range(1, 6):    # 1, 2, 3, 4, 5
    print(i)

# WHILE loop — runs until condition is False
count = 0
while count < 3:
    print(f"Count: {count}")
    count += 1

# Loop control
for i in range(10):
    if i == 3:
        continue    # skip 3, keep going
    if i == 7:
        break       # stop the loop entirely
    print(i)
```

---

### Functions
Functions let you write code once and reuse it.

```python
# Basic function
def greet(name):
    print(f"Hello, {name}!")

greet("Justin")   # Hello, Justin!

# Function with a return value
def add(a, b):
    return a + b

result = add(3, 5)
print(result)     # 8

# Default parameter values
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

print(greet("Justin"))              # Hello, Justin!
print(greet("Justin", "Sup"))       # Sup, Justin!

# Return multiple values (as a tuple)
def min_max(numbers):
    return min(numbers), max(numbers)

low, high = min_max([3, 1, 9, 4])
print(low, high)  # 1 9
```

---

### Reading & Writing Files
```python
# Write a file
with open("output.txt", "w") as f:
    f.write("Line 1\n")
    f.write("Line 2\n")

# Read a file — all at once
with open("output.txt", "r") as f:
    content = f.read()
    print(content)

# Read a file — line by line (better for large files)
with open("output.txt", "r") as f:
    for line in f:
        print(line.strip())

# Append to a file
with open("output.txt", "a") as f:
    f.write("Line 3\n")
```

> **Why `with`?** It automatically closes the file when the block ends, even if an error occurs. Always use it.

---

### Error Handling (Try / Except)
```python
# Without error handling — this crashes if file doesn't exist
# content = open("missing.txt").read()  ← BAD

# With error handling
try:
    with open("missing.txt", "r") as f:
        content = f.read()
except FileNotFoundError:
    print("File not found!")
except Exception as e:
    print(f"Unexpected error: {e}")
finally:
    print("This always runs")  # cleanup goes here
```

---

### Importing Modules
Python's power comes from its libraries.

```python
import os           # operating system stuff
import sys          # Python interpreter
import json         # read/write JSON
import datetime     # dates and times
import random       # random numbers
from pathlib import Path  # modern file paths

# Example: get today's date
today = datetime.date.today()
print(today)         # 2026-03-03

# Example: list files in a folder
for file in Path("C:/Users/Justin/Downloads").iterdir():
    print(file.name)
```

---

### List Comprehensions (Python Shortcut)
A clean way to build lists in one line.

```python
# Old way
squares = []
for i in range(10):
    squares.append(i ** 2)

# Comprehension way (same result)
squares = [i ** 2 for i in range(10)]

# With a filter
evens = [i for i in range(20) if i % 2 == 0]

# Works on strings too
words = ["hello", "world", "python"]
upper_words = [w.upper() for w in words]
```

---

## 3. Project 1 — Password Generator

**What it does:** Generates strong random passwords of any length with options to include/exclude character types.

**What you'll practice:** Functions, random module, string module, user input, loops.

**File:** `password_generator.py`

```python
import random
import string

def generate_password(length=16, use_upper=True, use_digits=True, use_symbols=True):
    """
    Generate a random password.

    Args:
        length (int): Password length. Default 16.
        use_upper (bool): Include uppercase letters.
        use_digits (bool): Include numbers.
        use_symbols (bool): Include symbols.

    Returns:
        str: The generated password.
    """
    # Build the character pool
    chars = string.ascii_lowercase  # always include lowercase

    if use_upper:
        chars += string.ascii_uppercase
    if use_digits:
        chars += string.digits
    if use_symbols:
        chars += string.punctuation

    if len(chars) == 0:
        raise ValueError("At least one character type must be selected.")

    # Guarantee at least one of each selected type
    password = []
    if use_upper:
        password.append(random.choice(string.ascii_uppercase))
    if use_digits:
        password.append(random.choice(string.digits))
    if use_symbols:
        password.append(random.choice(string.punctuation))

    # Fill the rest randomly
    password += random.choices(chars, k=length - len(password))

    # Shuffle so the guaranteed chars aren't always at the start
    random.shuffle(password)

    return "".join(password)


def main():
    print("=" * 40)
    print("        PASSWORD GENERATOR")
    print("=" * 40)

    # Get user preferences
    try:
        length = int(input("Password length (default 16): ") or 16)
        if length < 4:
            print("Minimum length is 4. Setting to 4.")
            length = 4
    except ValueError:
        print("Invalid input. Using default length of 16.")
        length = 16

    upper = input("Include uppercase? (Y/n): ").strip().lower() != "n"
    digits = input("Include numbers? (Y/n): ").strip().lower() != "n"
    symbols = input("Include symbols? (Y/n): ").strip().lower() != "n"

    how_many = int(input("How many passwords to generate? (default 1): ") or 1)

    print("\nGenerated Passwords:")
    print("-" * 40)
    for i in range(how_many):
        pwd = generate_password(length, upper, digits, symbols)
        print(f"  {i+1}. {pwd}")
    print("-" * 40)

    # Optionally save to file
    save = input("\nSave to passwords.txt? (y/N): ").strip().lower()
    if save == "y":
        with open("passwords.txt", "a") as f:
            from datetime import datetime
            f.write(f"\n--- Generated {datetime.now()} ---\n")
            for i in range(how_many):
                f.write(generate_password(length, upper, digits, symbols) + "\n")
        print("Saved to passwords.txt")


if __name__ == "__main__":
    main()
```

**Run it:**
```cmd
python password_generator.py
```

**Try extending it:**
- Add a `--length` command-line argument using `argparse`
- Copy the password to clipboard using `pyperclip` (`pip install pyperclip`)
- Add a password strength checker

---

## 4. Project 2 — Windows Event Log Parser

**What it does:** Reads Windows Security Event Logs, filters for login events, and outputs a summary report to a text file.

**What you'll practice:** `subprocess`, file I/O, dicts, functions, string parsing, working with real system data.

**File:** `event_log_parser.py`

> **Note:** Run this script as Administrator to access the Security log.

```python
import subprocess
import json
import datetime
from collections import defaultdict


# Event IDs we care about
EVENT_IDS = {
    "4624": "Successful Logon",
    "4625": "Failed Logon",
    "4634": "Logoff",
    "4648": "Explicit Credential Logon (RunAs)",
    "4720": "User Account Created",
    "4726": "User Account Deleted",
    "4740": "Account Locked Out",
}

LOGON_TYPES = {
    "2": "Interactive (Local)",
    "3": "Network",
    "4": "Batch",
    "5": "Service",
    "7": "Unlock",
    "8": "NetworkCleartext",
    "10": "RemoteInteractive (RDP)",
    "11": "CachedInteractive",
}


def get_events(event_id, max_events=100):
    """
    Pull Windows Event Log entries for a specific Event ID using PowerShell.
    Returns a list of event dicts.
    """
    ps_command = f"""
    Get-WinEvent -FilterHashtable @{{LogName='Security'; Id={event_id}}} `
        -MaxEvents {max_events} -ErrorAction SilentlyContinue |
    ForEach-Object {{
        $xml = [xml]$_.ToXml()
        $data = @{{}}
        $xml.Event.EventData.Data | ForEach-Object {{
            if ($_.Name) {{ $data[$_.Name] = $_.'#text' }}
        }}
        [PSCustomObject]@{{
            TimeCreated = $_.TimeCreated.ToString('yyyy-MM-dd HH:mm:ss')
            EventId     = $_.Id
            Message     = $_.Message -replace "`r`n", " "
            Data        = ($data | ConvertTo-Json -Compress)
        }}
    }} | ConvertTo-Json -Depth 5
    """

    result = subprocess.run(
        ["powershell", "-Command", ps_command],
        capture_output=True,
        text=True
    )

    if not result.stdout.strip():
        return []

    try:
        events = json.loads(result.stdout)
        # PowerShell returns a single object instead of array if only 1 result
        if isinstance(events, dict):
            events = [events]
        return events
    except json.JSONDecodeError:
        return []


def parse_logon_data(event):
    """Extract useful fields from an event's Data JSON."""
    try:
        data = json.loads(event.get("Data", "{}"))
    except (json.JSONDecodeError, TypeError):
        data = {}
    return data


def generate_report(output_file="event_report.txt"):
    """Pull events for all tracked IDs and write a summary report."""
    report_lines = []
    summary = defaultdict(int)
    failed_by_user = defaultdict(int)
    successful_by_user = defaultdict(int)

    report_lines.append("=" * 60)
    report_lines.append("  WINDOWS SECURITY EVENT LOG REPORT")
    report_lines.append(f"  Generated: {datetime.datetime.now()}")
    report_lines.append("=" * 60)

    for event_id, description in EVENT_IDS.items():
        print(f"Fetching Event ID {event_id} ({description})...")
        events = get_events(event_id, max_events=50)

        if not events:
            report_lines.append(f"\n[{event_id}] {description}: No events found.")
            continue

        report_lines.append(f"\n{'='*60}")
        report_lines.append(f"  [{event_id}] {description} ({len(events)} events)")
        report_lines.append(f"{'='*60}")

        for event in events:
            data = parse_logon_data(event)
            time = event.get("TimeCreated", "Unknown")
            user = data.get("TargetUserName", data.get("SubjectUserName", "Unknown"))
            logon_type_code = data.get("LogonType", "")
            logon_type = LOGON_TYPES.get(logon_type_code, logon_type_code)
            ip = data.get("IpAddress", data.get("WorkstationName", "-"))

            line = f"  {time} | User: {user:<20} | Type: {logon_type:<25} | Src: {ip}"
            report_lines.append(line)

            summary[description] += 1
            if event_id == "4624":
                successful_by_user[user] += 1
            elif event_id == "4625":
                failed_by_user[user] += 1

    # Summary section
    report_lines.append(f"\n{'='*60}")
    report_lines.append("  SUMMARY")
    report_lines.append(f"{'='*60}")
    for desc, count in summary.items():
        report_lines.append(f"  {desc:<35} {count} events")

    if failed_by_user:
        report_lines.append("\n  Failed Logins by User:")
        for user, count in sorted(failed_by_user.items(), key=lambda x: -x[1]):
            flag = " <-- INVESTIGATE" if count > 5 else ""
            report_lines.append(f"    {user:<25} {count} attempts{flag}")

    if successful_by_user:
        report_lines.append("\n  Successful Logins by User:")
        for user, count in sorted(successful_by_user.items(), key=lambda x: -x[1]):
            report_lines.append(f"    {user:<25} {count} logins")

    report_lines.append(f"\n{'='*60}")

    # Write to file
    output = "\n".join(report_lines)
    with open(output_file, "w") as f:
        f.write(output)

    print(f"\nReport saved to: {output_file}")
    print("\n--- SUMMARY ---")
    for desc, count in summary.items():
        print(f"  {desc}: {count}")


if __name__ == "__main__":
    generate_report()
```

**Run it (as Administrator):**
```cmd
python event_log_parser.py
```

**Output:** Creates `event_report.txt` with a full breakdown of login activity, failed attempts flagged for investigation, and per-user login counts.

**Try extending it:**
- Add `argparse` to accept `--days 7` to filter by date range
- Email the report using `smtplib`
- Feed the output into Splunk using the file monitor input

---

## 5. Useful Libraries to Know

| Library | What it's for | Install |
|---|---|---|
| `requests` | HTTP requests, calling APIs | `pip install requests` |
| `pandas` | Data analysis, CSV/Excel manipulation | `pip install pandas` |
| `paramiko` | SSH connections from Python | `pip install paramiko` |
| `pywin32` | Windows-native APIs (registry, COM, etc.) | `pip install pywin32` |
| `colorama` | Colored terminal output | `pip install colorama` |
| `argparse` | Command-line arguments (built-in) | — |
| `json` | Read/write JSON (built-in) | — |
| `subprocess` | Run shell commands from Python (built-in) | — |
| `pathlib` | Modern file path handling (built-in) | — |
| `logging` | Proper log messages instead of print() (built-in) | — |
| `schedule` | Run functions on a timer | `pip install schedule` |
| `rich` | Beautiful terminal output, tables, progress bars | `pip install rich` |

---

## 6. Quick Reference Cheat Sheet

```python
# String formatting
f"Hello {name}"                    # f-string (preferred)
"Hello {}".format(name)            # .format()

# List operations
lst = [1, 2, 3]
lst.append(4)                      # [1, 2, 3, 4]
lst.insert(0, 0)                   # [0, 1, 2, 3, 4]
lst.pop()                          # removes last
lst.sort()                         # in-place sort
sorted(lst)                        # returns new sorted list
lst[:2]                            # slice: first 2 items
lst[-1]                            # last item

# Dict operations
d = {"a": 1}
d["b"] = 2                         # add/update
d.get("c", "default")             # safe get
d.keys(), d.values(), d.items()    # iterate
"a" in d                           # check if key exists

# File paths (use pathlib, not strings)
from pathlib import Path
p = Path("C:/Users/Justin/file.txt")
p.exists()                         # True/False
p.parent                           # C:/Users/Justin
p.stem                             # file
p.suffix                           # .txt
p.read_text()                      # read contents

# Run a shell command
import subprocess
result = subprocess.run(["ipconfig"], capture_output=True, text=True)
print(result.stdout)

# Working with JSON
import json
data = {"key": "value"}
json_str = json.dumps(data)        # dict → JSON string
data = json.loads(json_str)        # JSON string → dict
with open("file.json", "w") as f:
    json.dump(data, f, indent=2)   # write to file
with open("file.json", "r") as f:
    data = json.load(f)            # read from file

# Datetime
from datetime import datetime, timedelta
now = datetime.now()
print(now.strftime("%Y-%m-%d %H:%M:%S"))
yesterday = now - timedelta(days=1)
```

---

## Next Steps

Once you're comfortable with the basics and these two projects, try:

1. **Automate something you do manually** — a folder cleaner, a report emailer, a file renamer
2. **Build a REST API caller** — use `requests` to pull data from a public API (e.g., weather, GitHub)
3. **Learn one framework** — `Flask` for web apps, or `click` for CLI tools
4. **Combine Python + Splunk** — write a script that generates test log data and feeds it into Splunk via the HEC (HTTP Event Collector) API

---

*SOP created for personal lab/learning use.*
