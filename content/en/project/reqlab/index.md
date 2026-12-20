---
title: "ReqLab — API Scenario Runner"
summary: "Chains API requests as JSON scenarios, verifies responses automatically, and exports Markdown/JUnit reports"
tags: ["Web", "tech-projects"]
date: 2026-12-20
image:
  filename: "featured.jpg"
links:
  - icon: github
    icon_pack: fab
    name: "GitHub"
    url: "https://github.com/s44158619-code/reqlab-api-scenario-runner"
---

## Overview

An independent project from the Fall 2026 semester that reduces the repetitive work of re-sending API requests and comparing responses by eye. Requests chained in a JSON scenario run in order, and status codes, JSON values, headers, and latency are verified automatically.

## Features

- Sequential multi-request scenarios with values extracted from earlier responses
- Step-by-step request, response, and assertion results in the browser
- Command-line runner (`npm run scenario`) with Markdown and JUnit XML reports
- Cancels stale runs so older results never overwrite the latest one
- Built-in mock API, 41 automated tests, GitHub Actions CI

## Tech stack

Node.js 24 · JavaScript ES Modules · HTML/CSS · Node.js Test Runner · GitHub Actions

## Role

- Set the project goals and scope, checked run results, and reviewed the final materials.
- AI tools (ChatGPT/Codex, Claude) were used for implementation, tests, and documentation; details are in the repository README.
