# 0001: Python project tooling

## Status
Accepted 2026-12-09

## Context
The problem needing solving was deciding which Python tool to use. The constraint was a tool that was industry standard.

## Options considered
uv - industry standard for new projects. Fast and all in one tool. Downside is it is new and being bought by OpenAI.

Poetry - mature and common in existing code but slower than uv, and newer projects are moving away from it.

pip + venv - built into Python, but because there is no lockfile, "works on my machine" type bugs are likely. Reads as beginner level as well.

## Decision
Decided to go with uv. It is the current industry standard while being fast and an all-in-one Python tool.

## Consequences
The downside is it is new, and small to mid-size companies may use Poetry, a more established Python tool. This is acceptable since switching is cheap thanks to `pyproject.toml`.

Using uv gives me a lockfile and matching installs.
