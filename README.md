# Shadow Case Register

> Work in progress. This repository describes a tool that is still being developed and tested within my PhD. The description will change as the tool does.

I maintain the Shadow Case Register as part of my PhD at TU Delft's Faculty of Architecture and the Built Environment. It is a structured, regularly updated register of circular area developments in the Netherlands and Northwest Europe that are comparable to the three research areas I study.

This repository explains how the register is organised and maintained. It does not include any code, prompts, configuration files, credentials or the actual data.

## Why it exists

My PhD examines three Dutch area developments in detail: Merwe-Vierhavens in Rotterdam, the Marineterrein in Amsterdam and Ringpark Zuid in Tilburg. The register records comparable projects for comparison. It serves two purposes:

1. It places the three research areas within the wider field of practice.
2. It also provides a way to test whether my findings hold in projects with comparable conditions.

## What it contains

The register consists of two parts:

| Part | Content |
|---|---|
| Case register | One entry per project, with location, scale, stage of development, declared circular ambitions and the main parties involved. It currently holds about 40 projects in eleven European countries. |
| Document register | Records of news, events, plans and policy documents per project, so that developments in each case can be followed over time. |

## How it is set up

![How the Shadow Case Register is updated and used](images/register-flow.svg)

- On fixed Mondays each month, one run updates the cases and looks for new comparable projects, and another updates the document register.
- A large language model (Anthropic's Claude) assigns initial codes to each new entry using a limited set of descriptive dimensions. These codes are a first pass for monitoring. I review the entries relevant to my research and correct the coding manually when necessary.
- The register is stored in my Obsidian vault. It includes a map, a page for each case and a comparison view that displays up to three cases side by side.
- Key documents are kept in institutional storage, separate from the register.

## What it looks like

[![An animated illustration of the Shadow Case Register: a case is clicked on the map, its case page opens, and three cases are compared side by side](images/register-demo.svg)](https://raw.githubusercontent.com/florensjocker/shadow-case-register/main/images/register-demo.svg)

*Illustration of the register in my vault, drawn with example data.* Click the image to see it at full size. The dashboard displays all cases on a map, indicates how many require review and presents a table with location, spatial type, phase and next check date. Selecting a case opens its page, which shows the area outline and buildings, key facts, a case profile compiled from key documents with every statement traced to its source and the findings. Up to three cases, including the research areas, can be viewed together for comparison.

## Scope

The register is kept strictly separate from the policy corpus of my PhD. That corpus is limited to the three research areas, assembled by hand and closes at a set date. The register, in contrast, is an ongoing effort to monitor the wider field.

## Status

I have used the register since autumn 2026 and continue to expand it monthly. I am still refining the coding and the search for new cases. Other researchers have expressed interest in the approach, and a general version that does not depend on a specific model may be developed later.

## Author

Florens Jocker, PhD researcher in Circular Area Development, TU Delft
[florensjocker.github.io](https://florensjocker.github.io), [ORCID 0009-0004-6345-1797](https://orcid.org/0009-0004-6345-1797)

The research is part of the ACT! consortium (Accelerating the Circular Transition), funded by NWO under NWA-ORC 2023, [doi.org/10.61686/YKEGF27760](https://doi.org/10.61686/YKEGF27760).

## Licence

The text in this repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may share and adapt it with credit to the author.
