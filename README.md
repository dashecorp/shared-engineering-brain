# Shared Engineering Brain

A public record set about the models, compute, tools, programs, subscription plans, AI agent harnesses and providers that engineering teams use: what each one is, what it costs, where it is going, and how a tool version was reviewed. Every record names its sources and the day it was observed. The site is at https://brains.dashecorp.com/engineering/.

## What is here

- `BRAIN.md`: the router, the first file to read.
- `MAP.md`: one line per record, its title linked to its file and its status, sorted by id, as the Brain Standard v0.1 writes a map. `topics/index.md` lists every record and source by type, with its lifecycle.
- `records/` and `sources/`: the records and the source records they cite.
- `reviews/`: stripped public copies of private tool security reviews, each the source of the tool records that cite it, pinned by its SHA-256 in those records.
- `topics/`, `bundles/`, `index/`, `data/`, `llms.txt` and `llms-full.txt`: generated from the records for each release.
- `kit/brain.mjs`: the reader, one Node file with no dependency (`node kit/brain.mjs find "<question>"`, then `get <id>`).
- `inbound.json`: the records of other public brains that cite a record here, each with its repository, pinned commit, file, page and SHA-256 (`schemas/inbound.schema.json`). It lists public repositories only, each checked as public without credentials; a private brain is never listed. The site shows them as "Referenced by" on the cited record's page.
- `schemas/`: the JSON Schemas of the records.
- `CHANGELOG.md`: what changed in this release, its tag, its digest and the index pin that the reader's `--pin` takes.

## Licences

- The data (the records, the source records, the documentation and the files generated from them) is under CC BY 4.0: `LICENSE-DATA`.
- The code (the reader kit and the schemas) is under the MIT License: `LICENSE`.

## How it is made

This repository is published by a release job and holds only its releases. Every commit and tag is written by that job. It takes no issues and no pull requests, and runs no workflow.
