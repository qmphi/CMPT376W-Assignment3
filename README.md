# LogLens - find all your log problems fast

LogLens is a simple command-line tool that counts the records in a CSV log file by log level (`INFO`, `WARN`, or `ERROR`). It runs locally on your computer, reads your file without changing it, and does not send your data anywhere. LogLens was made for undergraduate computing students and new technical interns who understand basic CSV files and have used a terminal, but have not used LogLens before.


## Requirements

- Python 3.10 or newer. LogLens uses only the Python standard library.
- A CSV log file with the columns described in **[Input format](#input-format)**.

Refer to [INSTALL.md](docs/INSTALL.md) for full setup instructions.

## Get started

To get started, get the project files by cloning this repository or downloading it as a ZIP file from GitHub, then extract the ZIP if you downloaded one. Next open a terminal in the repository root (contains `loglens.py`). Continue to [Using the program](#using-the-program)

## Input format

It expects CSV column headers named exactly timestamp, level (`INFO`, `WARN`, or `ERROR`), and message.

A sample file is included at `data/sample_logs.csv`.

## Using the program

From the repository root:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected result:

```text
Records matching ERROR: 2
```

Or omit the optional level:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected result:

```text
Records matching ALL: 6
```

To see valid command-line options:

```bash
python loglens.py --help
```

LogLens only counts records. It does not repair or modify your file, and it does not diagnose the cause of any problems in your system. It runs locally and does not transmit, upload, or store the input data outside the user's computer.

## Questions

If LogLens does not work as expected, review [INSTALL.md](docs/INSTALL.md), then contact the developers or open an issue in this repository. 
Please provide a description of the problem, and sanitized minimal example (command ran and error received) if possible. Ensure that it does not share private or sensitive log data.