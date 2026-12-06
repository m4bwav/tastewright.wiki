New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python).
2. tastewright itself, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

```text
claude plugin marketplace add m4bwav/tastewright
claude plugin install tastewright
```

Other agents: clone the repository and point the agent at `skills/tastewright/SKILL.md`.

## A first run

Check the script starts and see where the record lives:

```sh
python skills/tastewright/scripts/tw.py where
```

Then give a verdict in plain words, for example "keep that take, the lighting is right", and the agent records it with `tw.py add`.
