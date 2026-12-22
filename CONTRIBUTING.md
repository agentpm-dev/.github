# Contributing to AgentPM

Contributions to the public AgentPM CLI, SDKs and maintained examples are welcome. Bug fixes, tests, documentation improvements, example improvements and ideas for new capabilities all help the project.

## Choose the right repository

- [CLI and Harness](https://github.com/agentpm-dev/cli)
- [Node SDK](https://github.com/agentpm-dev/sdk-node)
- [Python SDK](https://github.com/agentpm-dev/sdk-python)
- [Examples](https://github.com/agentpm-dev/agentpm-examples)

Each repository's README describes its local development setup and verification commands. See [AgentPM documentation](https://agentpackagemanager.com/docs/latest) and [APDS 1.0.0](https://agentpackagemanager.com/standards/agentpm/1.0.0) for supported product behavior and the definition contract.

## Make a contribution

1. For a substantial feature, architectural change or change to a public contract, discuss the problem and proposed direction in an issue first. Small bug fixes and documentation corrections do not need a separate issue.
2. Work on a focused branch or fork. Keep changes scoped to the problem and follow the repository's existing conventions.
3. Add regression coverage for behavior changes, and update affected documentation. Run the relevant checks from the repository README.
4. Open a pull request explaining the change, why it is needed, how it was verified, and any compatibility or documentation impact. Note any checks you could not run.

Published Agent Packages, Components, Templates and versioned APDS contracts are compatibility surfaces. Do not rewrite a published artifact or an existing normative standard version in place. Consider existing packages, lockfiles, CLI/SDK integration and applicable runtimes when changing public behavior. Official releases, publishing credentials and release tags are managed by the maintainers.

AI-assisted contributions are welcome. Contributors remain responsible for understanding and verifying the changes they submit. Only contribute material you have permission to share under the repository's license, and preserve applicable third-party notices.

Be respectful and constructive. Keep discussions focused on the technical problem and avoid harassment or sharing private information.

## Report problems safely

For ordinary reproducible bugs, use the appropriate repository's issue tracker. For a suspected vulnerability, do not open a public issue or pull request with details; follow the [security reporting policy](https://github.com/agentpm-dev/.github/blob/main/SECURITY.md). For other help, see [Support](https://github.com/agentpm-dev/.github/blob/main/SUPPORT.md).
