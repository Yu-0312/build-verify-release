# Build Verify Release

A Codex skill for turning an AI-assisted software prototype into a working release with clear acceptance checks, independent review, fault detection, and an evidence-based release record.

This is an independent workflow inspired in part by [Garry Tan's description of an AI software factory](https://aistudio.google.com/learn/garry-tan-autonomous-software-factory-gemini-4). It does not reproduce his model setup or represent an official skill from him.

## Install in Codex

Clone this repository and copy it into your local skills directory:

```sh
git clone https://github.com/Yu-0312/build-verify-release.git
cp -R build-verify-release ~/.codex/skills/build-verify-release
```

Then ask Codex to use `$build-verify-release` on a game or app project. The skill also remains available for automatic selection when its description fits the task.

## Example

[Moon Tide](https://yu-0312.github.io/moontide-game/) is a playable cat-chef game built using this workflow. Its [source and tests](https://github.com/Yu-0312/moontide-game) and the [case note](references/moontide-case.md) show the acceptance checks and release evidence.
