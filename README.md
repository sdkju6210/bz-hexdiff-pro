<h1 align="center">Bz Hexdiff Pro - Hex Diff and Binary Patch Tool for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-6366f1?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>Bz Hexdiff Pro, hex diff tool, binary patch export, byte-level compare, offset navigation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Bz Hexdiff Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Windows Installer</h2>

<p align="center">
  <a href="https://sdkju6210.github.io/bz-hexdiff-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A firmware release engineer who has spent four years comparing production images against field dumps and tracking which bytes changed between builds. Most of that work runs through Bz Hexdiff Pro.

## Opening question

> Q: How does Bz Hexdiff Pro fit into a normal working day?

It is the first thing I open after a build finishes. I load the previous image as the reference and the new one as the target, then walk the difference map. The hex panes stay perfectly aligned by offset, so I am reading the same address on both sides without scrolling anything into place first.

## On the workflow

> Q: How do you start a comparison?

Load both files in the Compare dialog and let it scan. The region map at the top shows where the two images diverge, and I can jump straight to the first differing offset. For firmware I mark the expected padding ranges as ignored so the real changes stand out from the noise.

> Q: What takes up most of a working session?

Walking the difference list. I click a change, read both hex panes, check the side-by-side disassembly if it is code, and then move on. When a block looks intentional I rename the entry in the notes list so the next person knows what it was.

> Q: How do you deliver the result?
​
I export the patch from the inline editor, usually as a text patch or a raw delta, depending on who is consuming it. The offset column is kept in the export, which matters for the validation team. Then I save the session file so the review can be reopened later.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Byte grouping | 1-byte width by default, 4-byte for firmware |
| Auto-rescan | useful, but less reliable than a fresh compare |
| Offset labels | decimal offsets worth learning early |
| Notes list | underrated, the fastest way to hand over a session |
| Ignored regions | best kept minimal until the review is finished |

## Closing question

> Q: What would you tell someone starting with Bz Hexdiff Pro today?

Build a small set of ignored regions per project before the first real compare. Padding and uninitialized flash will otherwise bury the changes you care about, and you will spend the first hour clicking through rows that mean nothing.
​
## Notes

Bz Hexdiff Pro is a product of its respective vendor. Windows is a trademark of Microsoft Corporation. Screens and menus referenced in this interview may differ between releases.

<!-- m:f80b8c7f0b -->
