# About this copy

This repository is a plain copy of the aiohttp project, taken from its main branch
at commit 1290e69 (27 November 2026). aiohttp is licensed under Apache-2.0; its
licence file is kept unchanged in `LICENSE.txt`.

It is used only to replay old aiohttp pull requests for the proof of **Receipts**, a
tool that checks pull requests (which tests to run, why a test failed, missing tests,
the release note). For each replay, the main code is set back to how aiohttp was just
before one pull request, that pull request's change is opened here again, Receipts
comments on it, and the pull request is closed without merging. So the main code here
changes often, and is never a current version of aiohttp.

- It is not affiliated with the aiohttp project, and nothing here is sent to it.
- Replayed pull requests keep their titles and text with links and mentions of people
  removed, so no one is notified.
- Please report aiohttp problems to the aiohttp project, not here.
- aiohttp's own GitHub automation (`.github/`) was left out on purpose, so that
  nothing in this copy runs aiohttp's workflows or contacts its maintainers.
- The only workflows here are Receipts' own, under `.github/workflows/`.
