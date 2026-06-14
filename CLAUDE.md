# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**ADN Pay** is a financial platform aimed at digitizing and securing informal community financial practices — such as *tontines* (rotating savings clubs) and *entraides* (mutual aid groups) — while offering financial services adapted to the community's reality.

The project description is in French; the primary language context is French-speaking African community financial practices.

## Current State

This repository is in early initialization. As of the initial commit, only this `CLAUDE.md` and a `README.md` exist. No tech stack, build tooling, or source code has been committed yet.

When the stack is chosen and scaffolded, update this file with:
- Build, lint, and test commands
- Entry points and how to run the dev server
- Architectural decisions (state management, API layer, auth approach, etc.)
- Environment variable requirements

## Domain Context

Key domain concepts to understand when working on this codebase:

- **Tontine**: A rotating savings and credit association (ROSCA) where members contribute fixed amounts periodically and take turns receiving the pooled sum.
- **Entraide**: Mutual aid / community solidarity fund, often event-triggered (funeral, wedding, illness).
- **Informal finance**: These practices exist outside formal banking; the app's goal is to formalize them digitally without losing the social trust layer they depend on.

Security and data integrity are critical — members' money and social contracts are at stake.
