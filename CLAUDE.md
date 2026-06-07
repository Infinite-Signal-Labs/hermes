# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

This repository is currently a skeleton: it contains only `README.md` and `LICENSE`. There is no
source code, build configuration, dependency manifest, Docker setup, or test suite yet. There are
no commands to build, lint, run, or test because nothing has been implemented.

When you start adding code to this repo, update this file with:
- The actual build/lint/test/run commands (and how to run a single test) once a toolchain exists
- The real architecture once the codebase has enough structure to describe (e.g. how n8n,
  Docker, and the AI components fit together, where workflow definitions live, how services
  communicate)

Do not assume a particular stack, directory layout, or framework beyond what's stated below —
verify against the actual files present before describing structure here.

## Project description (from README)

> Self-hosted automation framework powered by n8n, Docker, and AI. Orchestrate workflows, manage
> integrations, and scale your automation infrastructure.

This is the only authoritative description of the project's intent at this stage. Treat it as
direction, not as an existing implementation — none of "n8n", "Docker", or "AI" components exist
in the repo yet.
