# tells

[![test](https://github.com/alidoganerr/tells/actions/workflows/test.yml/badge.svg)](https://github.com/alidoganerr/tells/actions/workflows/test.yml) [![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Points out the habits that make text and code read as machine-written, in English and Turkish. It doesn't rewrite anything; it lists the lines worth a second look.

<!-- tells: off -->
```
$ cat notes.md
# Release notes

We delve into a robust new parser — faster and simpler.

Bu sürümde hatalar giderilmektedir ve testler güncellenmektedir.

I hope this helps!

$ python3 tells.py notes.md
notes.md:3:4: stock-phrase: "delve"
notes.md:3:17: stock-phrase: "robust"
notes.md:3:35: em-dash: em dash; a comma, colon or full stop usually reads better
notes.md:5:47: tr-mektedir: giderilmektedir, güncellenmektedir
notes.md:7:1: chat-leftover: "I hope this helps"
```
<!-- tells: on -->

It's meant for a last pass before publishing a README, a post or a repo. Some hits will be fine as they are; treat the output as a reading list.

## Install and run

```
pipx install git+https://github.com/alidoganerr/tells
```

```
tells README.md
tells src/ docs/
tells --git .
tells --json . > findings.json
tells --format github docs/
tells --rules
```

It's a single file with no dependencies (Python 3.9+), so you can also skip the install and run `python3 tells.py` from a clone.

Each finding is `path:line:col: rule: detail`. The exit code is 1 when anything turns up. With `--format github` the findings are printed as workflow commands, which GitHub shows as warnings on the pull request.

## In Claude Code

The repo is also a Claude Code plugin with a `tells` skill. After writing or editing something you'll publish, the agent runs the checker and fixes the flagged lines without inventing anything new.

```
/plugin marketplace add alidoganerr/tells
/plugin install tells@tells
```

The skill is in `skills/tells/SKILL.md` if you want to copy it somewhere else.

## In CI

GitHub Action:

```yaml
- uses: actions/checkout@v5
  with:
    fetch-depth: 0          # only needed for git: true
- uses: alidoganerr/tells@v0.2.0
  with:
    paths: README.md docs
    ignore: em-dash
    git: true
```

The action uses that format. Findings on lines the pull request changed show up in the diff, the rest in the run summary.

pre-commit:

```yaml
- repo: https://github.com/alidoganerr/tells
  rev: v0.2.0
  hooks:
    - id: tells
```

## What it looks at

`.md`, `.markdown`, `.txt` and `.rst` files are read as prose. Fenced code blocks are skipped.

Most rules look at one line. Two look at the whole file: three or more list items that start with a bold label, and a file where at least a third of the paragraphs open with a linking word such as "Moreover", "Furthermore", "Ayrıca" or "Bunun yanı sıra" (three at least). Headings, lists, tables and quotes don't count as paragraphs. In `.py` files this one only looks inside a single docstring.

In `.py` files the prose rules run on comments and docstrings, and a few code habits are checked on top: docstrings that only repeat the name, banner comments, comments that say what the next line already says, very long test names, and files where nearly every function has a docstring. String literals are left alone.

With `--git` it also reads the commit messages on the current branch and flags assistant credit lines.

For Turkish there's a separate guide with examples: [yapay-zeka-turkcesi](https://github.com/alidoganerr/yapay-zeka-turkcesi). tells checks the parts of it that can be counted.

Turn rules off with `--ignore em-dash,stock-phrase`. To skip one line, put `tells: ignore` on it (in Markdown, `<!-- tells: ignore -->` keeps it invisible). A whole section can go between `<!-- tells: off -->` and `<!-- tells: on -->`.

The phrase lists sit at the top of `tells.py`. They're short on purpose and you'll likely want to edit them.

## Caveats

People write em dashes too, and every word on the stock list has legitimate uses. A clean run doesn't prove anything either.

The Turkish list is shorter than the English one. Matching is plain text, so a reworded phrase gets through.

Tests: `python3 -m unittest`. One of them runs the checker on this repo, so this README has to pass it as well.

Ali Doğaner. MIT licensed.
