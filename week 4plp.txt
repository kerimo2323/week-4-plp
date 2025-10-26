from pathlib import Path

def transform_line(line: str, line_number: int) -> str:
    """Customize your transformation logic here."""
    return f"{line_number:04d}: {line.rstrip().upper()}\n"

def transform_file(input_path: Path, output_path: Path) -> None:
    with input_path.open("r", encoding="utf-8") as infile, \
         output_path.open("w", encoding="utf-8") as outfile:
        for idx, original_line in enumerate(infile, start=1):
            outfile.write(transform_line(original_line, idx))

if __name__ == "__main__":
    src = Path("input.txt")
    dst = Path("output.txt")
    transform_file(src, dst)
    print(f"Transformed {src} → {dst}")


    from pathlib import Path

def prompt_and_read_file() -> None:
    filename = input("Enter the filename to read: ").strip()
    path = Path(filename)

    try:
        with path.open("r", encoding="utf-8") as file:
            contents = file.read()
    except FileNotFoundError:
        print(f"Error: '{path}' was not found. Please check the filename and try again.")
    except PermissionError:
        print(f"Error: Permission denied for '{path}'. Try a different file or adjust permissions.")
    except OSError as exc:
        print(f"Unexpected OS error while reading '{path}': {exc}")
    else:
        print("File contents:\n")
        print(contents)

if __name__ == "__main__":
    prompt_and_read_file()