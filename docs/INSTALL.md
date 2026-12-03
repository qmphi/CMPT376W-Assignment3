# How to setup LogLens and use it

These instructions are for undergraduate computing students and new technical interns who understand basic CSV files and have used a terminal, but have not used LogLens. Commands in these instructions will use `python`, but some computers use `python3` or `py` instead.

## Requirements 

* Python 3.10 or newer. LogLens uses only the Python standard library, so nothing else needs to be installed.
* A CSV log file containing as described in [README](../README.md#input-format)

## Getting the program

Get LogLens by going to this repository's front page and selecting the green button labeled **Code** and clicking **download ZIP**. Then the extracted is root of your repository. Make sure your terminal is also in repository root where you extracted loglens.py. Once done you can move on to the next step.

## Running a check

First, ensure you have a CSV file from your logging system. The CSV file needs the columns `timestamp`, `level`, and `message` or the tool might fail. Run LogLens on the included sample file:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected result:

```text
Records matching ALL: 6
```

To count only one level, add `--level`:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected result:

```text
Records matching ERROR: 2
```

For your own files, type:
```bash 
python loglens.py --file path/to/your-log.csv --level ERROR`
```

**Note:** `--file` is required. `--level` is optional and accepts `INFO`, `WARN`, or `ERROR` (uppercase).
This will print the number of matching records. You can find the example data [here](../data/sample_logs.csv).

To see all valid options, run:

```bash
python loglens.py --help
```

## Problems and fixes

If you see a "file not found" error, make sure your loglens.py command contains `--file`. If the software complains about the CSV, double check that your columns match the required ones. If none of these work, open a public GitHub issue and provide a description of your problem with a sanitized minimal example. Do not post private or sensitive log data in a public issue.
