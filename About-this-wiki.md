This wiki complements the [plaintextaccounting.org](https://plaintextaccounting.org) static site. The balance of content between these is TBD/evolving. (2022-02 announcement: [ledger](https://groups.google.com/g/ledger-cli/c/-ylWBNTUC9Q), [beancount](https://groups.google.com/g/beancount/c/_xtg1XVbbCk), [hledger](https://groups.google.com/g/hledger/c/bLxVpYEklk4) lists)

Maintenance of both is coordinated in the [#plaintextaccounting chat room](https://plaintextaccounting.org/#newsdiscussion) on Matrix/Libera.chat, led by Simon Michael. All help is welcome!

## Goals

Current goals (2022):
- a page for each common transaction or situation
- showing example journal entries, variations and alternative techniques
- ready to use with one or more of the [PTA tools](https://plaintextaccounting.org/#plain-text-accounting-apps). Showing multiple tool-specific versions is welcome but not required. Translation/porting tips are also welcome.
- automatically tested against tools' current release (some day)
- crowd-sourced, human-organised, kept clean
- relatively stable urls/ids, easily referenceable from chat rooms, docs and software
- where helpful, consolidate work from/sync with [tool](https://github.com/ledger/ledger/wiki)-[specific](https://hledger.org/cookbook.html#accounting-tasks) [sites](https://beancount.github.io/docs/command_line_accounting_cookbook.html) to reduce duplicated effort and increase traction
- appropriate combined use of reader-friendly plaintextaccounting.org site and editor-friendly github wiki

## Shortcut urls

`https://wiki.plaintextaccounting.org[/PAGE]` works as a shortcut, and the Github wiki is case- and space/hypen-insensitive, so eg any of these will work: \
[wiki.plaintextaccounting.org](https://wiki.plaintextaccounting.org) \
<a href="https://wiki.plaintextaccounting.org/borrowing and lending">wiki.plaintextaccounting.org/borrowing and lending</a> \
[wiki.plaintextaccounting.org/Borrowing-and-Lending](https://wiki.plaintextaccounting.org/Borrowing-and-Lending) 

## Tools

Both VS Code and Obsidian work well for editing this wiki locally. 
See the repo URL in the sidebar, eg:
```
git clone https://github.com/plaintextaccounting/plaintextaccounting.wiki.git
```

Obsidian's `[[Wiki Links]]` are compatible enough with Github's to be useful. Note:
- Obsidian creates spaced page names and Github creates hyphenated-page-names by default. 
  Spaced page names work fine on Github so it might be preferable to use those for most efficient local editing.
- Obsidian puts alternate link text last (`[[PAGE|LINKTEXT]]`), Github puts it first `[[LINKTEXT|PAGE]]`.

## Content

A current goal for this wiki is to collect concise useful example journal entries for all common accounting situations.
These are organized into topic pages which get linked on [[Home]].
On these pages, focus on showing example journal entries, optionally with links to longer / related content at the end ("See also"). Inline discussion is ok too when needed.

Try to make examples reasonably reproducible.

In example data blocks, it might be useful to note a filename as a comment on the first line,
and to keep filenames unique within the page. 
This gives example commands something to reference,
facilitates trying out and comparing variations,
and could help automated testing in future.
