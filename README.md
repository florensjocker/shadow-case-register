# Shadow Case Register

> Work in progress. This repository describes a tool that is still being developed and tested within my PhD. The description will change as the tool does.

The Shadow Case Register is a structured, continuously updated register of circular area developments in the Netherlands and Northwest Europe that are comparable to the three research areas of my PhD. It is part of my PhD research at the Faculty of Architecture and the Built Environment, TU Delft.

This repository only describes how the register works and how it is set up. It does not contain code, prompts, configuration, credentials or the register's data.

## Why it exists

My PhD studies three Dutch area developments in depth: Merwe-Vierhavens in Rotterdam, the Marineterrein in Amsterdam and Ringpark Zuid in Tilburg. The register keeps track of comparable projects alongside them. It serves three purposes:

1. It places the three research areas within the wider field of practice.
2. It shows where findings can be checked against projects with comparable conditions.
3. It provides alternative cases should access to one of the research areas be lost.

## What it contains

The register has two parts:

| Part | Content |
|---|---|
| Case register | One entry per project, with location, scale, stage of development, declared circular ambitions and the main parties involved. It currently holds about 40 projects in eleven European countries. |
| Document register | Records of news, events, plans and policy documents per project, so that developments in each case can be followed over time. |

## How it is set up

![How the Shadow Case Register is updated and used](images/register-flow.svg)

- On fixed Mondays each month, one run updates the cases and looks for new comparable projects, and another updates the document register.
- A large language model codes each new entry on a small set of descriptive dimensions. These codes are a first pass for monitoring. I check the entries that matter for my research and correct the coding where needed.
- The register lives in my Obsidian vault, with a map, a page per case and a view that compares up to three cases side by side.
- Key documents are stored in institutional storage, separate from the register itself.

## What it looks like

[![An animated illustration of the Shadow Case Register: a case is clicked on the map, its case page opens, and three cases are compared side by side](images/register-demo.svg)](https://raw.githubusercontent.com/florensjocker/shadow-case-register/main/images/register-demo.svg)

*Illustration of the register in my vault, drawn with example data.* Click the image to see it at full size. The dashboard shows all cases on a map, how many are due for a check, and a table with location, spatial type, phase and next check. Clicking a case opens its page, with the area outline and its buildings, key facts, a case profile built from the key documents with each statement traced to its source, and the findings. Up to three cases, including the research areas, can be compared side by side in one view.

## Scope

The register is kept strictly separate from the policy corpus of my PhD. That corpus covers only the three research areas, is compiled by hand and closes at a fixed date. The register is ongoing monitoring of the wider field.

## Status

In use since autumn 2026 and growing each month. I am still refining the coding and the search for new cases. Other researchers have asked about the approach, and a general, model-independent version may follow.

## Author

Florens Jocker, PhD researcher in Circular Area Development, TU Delft
[florensjocker.github.io](https://florensjocker.github.io), [ORCID 0009-0004-6345-1797](https://orcid.org/0009-0004-6345-1797)

The research is part of the ACT! consortium (Accelerating the Circular Transition), funded by NWO under NWA-ORC 2023, [doi.org/10.61686/YKEGF27760](https://doi.org/10.61686/YKEGF27760).

## Licence

The text in this repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it with credit to the author.
