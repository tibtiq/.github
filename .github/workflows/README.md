# Overview

This directory contains my reusable github workflows.

## How to setup a language CI for a new repository

- Create a github workflow `.github\workflows\ci.yml` in the repo
- Add the following code to the file and replace `LANGUAGE` with the language you're working with
- Add the `with:` option if you want to run the CI on a specific folder

```
name: CI

on:
  workflow_dispatch: # allows manual trigger
  push:
    branches: [ main ] # Only runs when code is merged/pushed directly to main
  pull_request:
    branches: [ main ] # Only runs when a PR targets the main branch

jobs:
  LANGUAGE-ci:
    uses: tibtiq/.github/.github/workflows/LANGUAGE-ci.yaml@main
    with:
      working-directory: RELATIVE_DIRECTORY

```
