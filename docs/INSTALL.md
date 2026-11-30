# How to install LogLens and use it

These instructions are for undergraduate computing students and new technical interns who understand basic CSV files and have used a terminal, but have not used LogLens. Commands in these instructions will use python, but some computers use python 3 or py instead.

## Requirements 

* Python 3.10 or newer.
* A file containing logs from your computer or a work system.

## Getting the program

Get LogLens by going to this repository's front page and look for the green button labeled code and clicking download ZIP. Then extract it to the root of your project directory. Make sure your terminal is also in the root of your project directory where you extracted loglens.py. Once done you can move on to the next step.

## Running a check

First, take a CSV file from your logging system and put it in the project directory. The CSV file needs the columns `timestamp`, `level`, and `message` or the tool might fail. Run the following to test your CSV:

`python loglens.py --file data/sample_logs.csv`

For your own files, type `python loglens.py --file /Users/alex/Desktop/system-log.csv --level ERROR`. This will print results when the analysis is over. You can find the example data [here](../data/sample_logs.csv).

## Problems and fixes

If you see a "file not found" error, make sure you loglens.py command contains `--file`. If the software complains about the CSV, double check that your columns match the required ones. If none of these works, open a public GitHub issue and provided a description of your problem with a sanitized minimal example. DO NOT post private or sensitive log data with your Github issue if you wish for it to remain private.
