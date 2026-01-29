# password-generator
import secrets
import string
from datetime import datetime
from pathlib import Path


# -----------------------------
# Helper functions
# -----------------------------

def get_timestamp():
    return datetime.now().strftime("%A %B %d, %Y %I:%M:%S %p")


def ensure_directory(path):
    path.mkdir(parents=True, exist_ok=True)


def log_password(directory, password):
    ensure_directory(directory)
    file_path = directory / "Generated_Passwords.txt"
    with open(file_path, "a") as file:
        file.write(f"{get_timestamp()} | {password}\n")


# -----------------------------
# Password generators
# -----------------------------

def generate_memorable(num_words, case_style, word_list):
    password_parts = []

    for _ in range(num_words):
        word = secrets.choice(word_list)

        if case_style == "upper":
            word = word.upper()
        elif case_style == "title":
            word = word.title()
        elif case_style == "random":
            word = secrets.choice([word.lower(), word.upper(), word.title()])
        else:
            word = word.lower()

        digit = str(secrets.randbelow(10))
        password_parts.append(word + digit)

    return "-".join(password_parts)


def generate_random(length, include_punctuation, disallowed):
    characters = string.ascii_letters + string.digits

    if include_punctuation:
        characters += string.punctuation

    characters = "".join(c for c in characters if c not in disallowed)

    return "".join(secrets.choice(characters) for _ in range(length))


# -----------------------------
# Main program
# -----------------------------

def main():
    print("Debug: Starting main function")  # Debug statement
    base_dir = Path(__file__).parent
    memorable_dir = base_dir / "Memorable"
    random_dir = base_dir / "Random"
    words_file = base_dir / "top_english_nouns_lower_100000.txt"

    if not words_file.exists():
        print("Debug: Word list file not found.")  # Debug statement
        print("Word list file not found.")
        return

    with open(words_file, "r") as file:
        words = [line.strip() for line in file if line.strip()]

    print("Choose mode:")
    print("1 - Interactive")
    print("2 - Generate 1000 random passwords")
    try:
        choice = input("Enter choice: ")
        print(f"Debug: User entered choice: {choice}")  # Debug statement
    except Exception as e:
        print(f"Debug: Error during input: {e}")  # Debug statement
        return

    if choice == "1":
        try:
            pw_type = input("Password type (memorable/random): ").lower()
            print(f"Debug: User entered password type: {pw_type}")  # Debug statement
        except Exception as e:
            print(f"Debug: Error during password type input: {e}")  # Debug statement
            return

        if pw_type == "memorable":
            try:
                num_words = int(input("Number of words: "))
                print(f"Debug: User entered number of words: {num_words}")  # Debug statement
                case_style = input("Case (lower, upper, title, random): ").lower()
                print(f"Debug: User entered case style: {case_style}")  # Debug statement
            except Exception as e:
                print(f"Debug: Error during memorable password input: {e}")  # Debug statement
                return

            password = generate_memorable(num_words, case_style, words)
            log_password(memorable_dir, password)
            print("Generated password:", password)

        else:
            try:
                length = int(input("Password length: "))
                print(f"Debug: User entered password length: {length}")  # Debug statement
                punct = input("Include punctuation? (y/n): ").lower() == "y"
                print(f"Debug: User entered include punctuation: {punct}")  # Debug statement
                disallowed = input("Characters to exclude: ")
                print(f"Debug: User entered disallowed characters: {disallowed}")  # Debug statement
            except Exception as e:
                print(f"Debug: Error during random password input: {e}")  # Debug statement
                return

            password = generate_random(length, punct, disallowed)
            log_password(random_dir, password)
            print("Generated password:", password)

    else:
        print("Debug: Generating 1000 passwords")  # Debug statement
        for _ in range(1000):
            if secrets.choice([True, False]):
                password = generate_memorable(
                    num_words=secrets.choice([2, 3, 4]),
                    case_style=secrets.choice(["lower", "upper", "title", "random"]),
                    word_list=words,
                )
                log_password(memorable_dir, password)
            else:
                password = generate_random(
                    length=secrets.choice([12, 16, 20]),
                    include_punctuation=secrets.choice([True, False]),
                    disallowed=" "
                )
                log_password(random_dir, password)

        print("1000 passwords generated successfully.")


if __name__ == "__main__":
    main()
    
## Purpose
The purpose of this project is to practice using built-in Python modules and libraries in a practical, real-world scenario by creating a password generator. The program generates either memorable or random passwords and logs them with timestamps.

## Features
- Generates **memorable passwords** using random words and digits
- Generates **random passwords** using letters, numbers, and optional punctuation
- Automatically creates required directories
- Logs passwords with creation date and time
- Generates 1000 passwords to verify functionality

## How to Use
2. Choose interactive mode.
3. Select either:
- `memorable`
- `random`
4. Enter the requested inputs.
5. The password will display and be saved automatically.

### Bulk Test Mode
- Select the option to generate 1000 passwords.
- Password type is randomly chosen each time.
- Results are stored in their respective directories.

## Input
- Number of words and case style (memorable)
- Length, punctuation option, and excluded characters (random)

## Output
- Generated password displayed in console
- Passwords saved to:
- `Memorable/Generated_Passwords.txt`
- `Random/Generated_Passwords.txt`

## Libraries Used
- pathlib
- secrets
- string
- datetime

### Interactive Mode
1. Run the program:
