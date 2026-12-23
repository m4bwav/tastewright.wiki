<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `tw.py` 0.1.2, printed from the tool's own help.

| command | what it does |
|---|---|
| [`where`](#where) | the record file, how many verdicts it holds, and the sibling records found |
| [`add`](#add) | record one verdict |
| [`import`](#import) | take the verdicts from answered askwright sets |
| [`show`](#show) | list verdicts, by medium or work |

## where

The record file, how many verdicts it holds, and the sibling records found

<details><summary>Usage and options</summary>

```text
usage: tw.py where [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## add

Record one verdict

<details><summary>Usage and options</summary>

```text
usage: tw.py add [-h] --medium MEDIUM --work WORK --item ITEM --verdict VERDICT [--words WORDS]
                 [--over OVER] [--file FILE] [--source SOURCE] [--date DATE] [--weak]

options:
  -h, --help         show this help message and exit
  --medium MEDIUM
  --work WORK
  --item ITEM
  --verdict VERDICT
  --words WORDS
  --over OVER
  --file FILE
  --source SOURCE
  --date DATE
  --weak
```

</details>

## import

Take the verdicts from answered askwright sets

<details><summary>Usage and options</summary>

```text
usage: tw.py import [-h] --medium MEDIUM [--work WORK] [--dry-run] dirs [dirs ...]

positional arguments:
  dirs

options:
  -h, --help       show this help message and exit
  --medium MEDIUM
  --work WORK
  --dry-run
```

</details>

## show

List verdicts, by medium or work

<details><summary>Usage and options</summary>

```text
usage: tw.py show [-h] [--medium MEDIUM] [--work WORK] [--siblings] [--limit LIMIT]

options:
  -h, --help       show this help message and exit
  --medium MEDIUM
  --work WORK
  --siblings
  --limit LIMIT
```

</details>
