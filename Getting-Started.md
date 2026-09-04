# Getting Started

## Installation

```bash
npm install -g gitwe
```

Or run without installing: `npx gitwe --help`

## Initialize a Workflow

```bash
gitwe init --preset classic
```

## Start a Feature

```bash
gitwe start feature login-page
```

## Finish and Push

```bash
gitwe finish feature/login-page --push
```

If conflicts occur, resolve them and run:

```bash
gitwe finish --continue
```

For a detailed walkthrough, see the [First Workflow Guide](https://github.com/idmdakhi/gitwe/blob/develop/docs/getting-started/first-workflow.md).
