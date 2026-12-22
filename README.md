<h1 align="center">Codestory Aide - Code Documentation Generator for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-44cc11?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Codestory Aide - code documentation, Markdown output, comment drafting, repository indexing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Codestory Aide on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Grab the Installer</h2>

<p align="center">
  <a href="https://jia-isabella.github.io/codestory-aide/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user
​
A contract .NET developer who maintains internal line-of-business apps for small manufacturing firms. Has used Codestory Aide for about two years, mostly to produce handover docs and keep comment coverage sane on inherited codebases nobody else wants to touch.

## Opening question

> Q: What does Codestory Aide actually do for you on a normal Tuesday?

It drafts the documentation I would otherwise put off. I run the repository indexer over a solution I have just taken over, then work through the source analysis view file by file. The inline comment drafting does the boring half, and I rewrite the parts where the code is genuinely strange.
​
## On the workflow

> Q: How do you start a new documentation project?

I point Codestory Aide at the solution, let the repository indexer finish, and then prune the include list. It picks up generated files and vendored libraries by default, and leaving those in makes the output noisy. The first pass through the index view takes ten minutes and saves an hour later.

> Q: What does the middle of a session look like?

I live in the source analysis panel. It groups symbols by project, and I walk down the list marking what deserves prose and what just needs a one-line summary. The inline comment drafting runs on selection rather than the whole file, which I prefer, because I stay in control of what gets written.

> Q: How do you finish and hand something over?

I use the Markdown export with one file per project and a combined index. Before that I run the coverage pass to see which public members have no comment at all. Anything still blank after that is deliberate, not forgotten, and I can say so in the handover note.
​
## Hot takes

| Topic | Hot take |
|---|---|
| Auto comments | fine as a first draft, never ship unread |
| Full repo indexing | worth the wait on first run |
| Comment coverage | good metric, bad target |
| Markdown output | best kept at defaults |
| Comment templates | worth learning early |

## Closing question

> Q: What would you tell someone starting with Codestory Aide today?

Turn on the coverage report from day one and treat it as a to-do list rather than a score. The number will look bad on any codebase you did not write, and that is the point. Everything else in the tool is easier to learn once you accept that.

## Notes

Windows is a trademark of Microsoft Corporation. Codestory Aide is an independent tool and is not affiliated with or endorsed by Microsoft. File formats and behaviour described here reflect the current release and may change between versions.

<!-- m:58e8ffe204 -->

