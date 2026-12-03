# LogLens - log record counter

LogLens is a simple command-line tool that counts the records in a CSV log file by log level (`INFO`, `WARN`, or `ERROR`). It runs locally on your computer, reads your file without changing it, and does not send your data anywhere. LogLens was made for undergraduate computing students and new technical interns who understand basic CSV files and have used a terminal, but have not used LogLens before.

## Requirements

- Python 3.10 or newer. LogLens uses only the Python standard library.
- A CSV log file containing as described in [Input format](#input-format).

Refer to [INSTALL.md](docs/INSTALL.md) for full setup instructions.

## Get started

Get LogLens by going to this repository's front page and selecting the green button labeled **Code** and clicking **download ZIP**. Then extract it to the root of your repository. Make sure your terminal is also in the root of your repository root where you extracted loglens.py. Continue to [Using the program](#using-the-program).

## Input format

LogLens expects CSV column headers named exactly `timestamp`, `level` (`INFO`, `WARN`, or `ERROR`), and `message`.

A sample file is included at `data/sample_logs.csv`.

## Using the program

From the repository root:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

**Note:** `--file` is required. `--level` is optional and accepts `INFO`, `WARN`, or `ERROR` (uppercase). If `python` does not work on your computer, try `python3` or `py`.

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

LogLens only counts records. It does not repair or modify your file, and it does not diagnose the cause of any problems in your system.

## Questions

If LogLens does not work as expected, review [INSTALL.md](docs/INSTALL.md), then contact the developers or open an issue in this repository. Please provide a description of the problem and, if possible, include a sanitized minimal example (command ran and error received). Do not share private or sensitive log data.