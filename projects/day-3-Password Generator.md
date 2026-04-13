
*   Goal: Create a simple working Python tool for a Password Generator.
    *   Deliverables: Python code, `README.md`, and `requirements.txt`.
    *   Requirements: Simple, working, functional.

    *   Input: Password length, options for character types (uppercase, lowercase, digits, symbols).
    *   Logic: Use the `secrets` module (more secure than `random` for passwords) to pick characters from the chosen pools.
    *   Output: A generated password string.

    *   *Imports:* `secrets`, `string`, `argparse` (to make it a CLI tool).
    *   *Function:* `generate_password(length, use_upper, use_lower, use_digits, use_special)`.
    *   *Main block:* Handle command-line arguments.

    *   *Refining the logic:*
        *   Ensure at least one character from each selected set is included (to guarantee the requirements are met).
        *   Fill the rest of the length randomly.
        *   Shuffle the final result.

    *   Explain what it is.
    *   How to install.
    *   How to run.
    *   Examples.

    *   Since I'm using standard libraries (`secrets`, `string`, `argparse`), no external packages are strictly necessary. However, to follow the prompt's requirement for a `requirements.txt`, I'll include it (even if empty or noting that it's standard library only). *Self-correction: I'll keep it empty or just add a comment, but maybe I can add `colorama` for a bit of polish to make the tool look better.* Let's stick to pure Python for "simplicity" unless I want to show off. I'll stick to standard lib for zero-dependency ease, but provide the file as requested.

    *   *File 1: `password_gen.py`*
    *   *File 2: `requirements.txt`*
    *   *File 3: `README.md`*
This is a complete, professional implementation of a Command Line Interface (CLI) Password Generator. I have used the `secrets` module instead of `random` because `secrets` is cryptographically strong and specifically designed for passwords.

### 1. The Python Code (`password_gen.py`)

```python
import secrets
import string
import argparse
import sys

def generate_password(length=16, use_upper=True, use_lower=True, use_digits=True, use_special=True):
    """Generates a secure random password based on user preferences."""
    
    # Define character pools
    chars = {
        'upper': string.ascii_uppercase,
        'lower': string.ascii_lowercase,
        'digits': string.digits,
        'special': string.punctuation
    }

    # Build the pool of allowed characters
    pool = ""
    required_chars = []

    if use_upper:
        pool += chars['upper']
        required_chars.append(secrets.choice(chars['upper']))
    if use_lower:
        pool += chars['lower']
        required_chars.append(secrets.choice(chars['lower']))
    if use_digits:
        pool += chars['digits']
        required_chars.append(secrets.choice(chars['digits']))
    if use_special:
        pool += chars['special']
        required_chars.append(secrets.choice(chars['special']))

    if not pool:
        print("Error: At least one character type must be selected.")
        sys.exit(1)

    if length < len(required_chars):
        print(f"Error: Length must be at least {len(required_chars)} to accommodate selected character types.")
        sys.exit(1)

    # Fill the rest of the password length with random choices from the pool
    remaining_length = length - len(required_chars)
    password_list = required_chars + [secrets.choice(pool) for _ in range(remaining_length)]

    # Shuffle the list to ensure the required characters aren't always at the start
    secrets.SystemRandom().shuffle(password_list)

    return "".join(password_list)

def main():
    parser = argparse.ArgumentParser(description="Secure Password Generator")
    
    # Adding arguments
    parser.add_argument("-l", "--length", type=int, default=16, help="Length of the password (default: 16)")
    parser.add_argument("--no-upper", action="store_false", dest="upper", help="Exclude uppercase letters")
    parser.add_argument("--no-lower", action="store_false", dest="lower", help="Exclude lowercase letters")
    parser.add_argument("--no-digits", action="store_false", dest="digits", help="Exclude numbers")
    parser.add_argument("--no-special", action="store_false", dest="special", help="Exclude special characters")
    
    # Set defaults for flags to True
    parser.set_defaults(upper=True, lower=True, digits=True, special=True)

    args = parser.parse_args()

    password = generate_password(
        length=args.length, 
        use_upper=args.upper, 
        use_lower=args.lower, 
        use_digits=args.digits, 
        use_special=args.special
    )

    print(f"\nGenerated Password: {password}\n")

if __name__ == "__main__":
    main()
```

---

### 2. The Requirements File (`requirements.txt`)

Since this tool uses only Python's built-in standard libraries (`secrets`, `string`, `argparse`), there are no external dependencies to install. However, I am providing the file as requested.

```text
# No external dependencies required. 
# This tool uses the Python Standard Library.
```

---

### 3. The Documentation (`README.md`)

```markdown
# Secure Password Generator

A simple, lightweight Python CLI tool to generate cryptographically secure passwords.

## Features
- **Secure**: Uses the `secrets` module for cryptographically strong random numbers.
- **Customizable**: Control password length and character types (uppercase, lowercase, digits, and symbols).
- **Guaranteed Composition**: If a character type is selected, the tool guarantees at least one character from that set is included in the password.

## Installation

1. Clone this repository or download the `password_gen.py` file.
2. Ensure you have Python 3.6+ installed on your system.

## Usage

Run the script from your terminal:

### Basic Usage (Default: 16 chars, all types included)
```bash
python password_gen.py
```

### Custom Length
To generate a 32-character password:
```bash
python password_gen.py -l 32
```

### Excluding Character Types
To generate a password without special characters and numbers:
```bash
python password_gen.py --no-special --no-digits
```

### Example: Short Alphanumeric Password
```bash
python password_gen.py -l 8 --no-special
```

## Arguments Reference
| Argument | Long Form | Description |
|----------|-----------|-------------|
| `-l` | `--length` | Set password length (Integer) |
| N/A | `--no-upper` | Exclude uppercase letters |
| N/A | `--no-lower` | Exclude lowercase letters |
| N/A | `--no-digits` | Exclude numbers |
| N/A | `--no-special` | Exclude symbols/punctuation |
```

### How to run it:
1. Save the first block as `password_gen.py`.
2. Save the second block as `requirements.txt`.
3. Save the third block as `README.md`.
4. Run `python password_gen.py` in your terminal.