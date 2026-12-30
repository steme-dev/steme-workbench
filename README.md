# Steme Workbench

A window on a standard while a coding agent writes it. The agent writes, steme checks, and the window draws what steme says.

This is where its issues are. Its code is not public.

## Install

An early version, for macOS on Apple silicon:

    brew install steme-dev/tap/steme steme-dev/tap/steme-workbench

Then, in the folder of a project:

    steme-workbench open

## When something goes wrong

[Open an issue](https://github.com/steme-dev/steme-workbench/issues/new), and say what you were doing. From `0.1.0-pre.2` on,
this begins one for you, filled in with what failed:

    steme-workbench report --issue

Before that version, `steme-workbench report` writes a file: read it, then add what matters of it to your issue. Issues are
public.

## Licence

You may use the program free of charge, at your own risk, and nothing else: [`LICENSE.txt`](LICENSE.txt).
