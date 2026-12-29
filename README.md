# Qeron Stack

[Русская документация](ru/README.md)

A portable collection of skills and MCP integrations for AI agents. Current stack version: **A-0.2.0**.

## Start with Qeron Skills Setup

**[Open the English setup skill](setup/qeron-skills-setup/SKILL.md)** · **[Download the English skill](https://raw.githubusercontent.com/QXIKmIJ/Qeron-Stack/main/setup/qeron-skills-setup/SKILL.md)** · **[Русский скилл установки](ru/setup/qeron-skills-setup/SKILL.md)**

Send your agent a link to this repository or directly to the Setup skill. A bare link starts setup in the current client: Setup installs the compatible stack if it is absent or updates the already installed components if present. If you ask for an explanation, a plan, or a security review instead, Setup makes no changes. You can also give an explicit request:

> Install Qeron Stack in my current client using Qeron Skills Setup. Check the environment, install compatible components, configure MCP and the profile, then verify the result. Give me the exact step when you need me to act.

Say “plan only” to preview without changes. On a full installation, QGENT becomes the primary profile by default and the previous instructions are preserved. If you choose a different profile or ask to keep the previous profile primary, Setup follows that choice.

## What's included

- [Skills](docs/SKILLS.md): 163 bundled folders from 220 unique entries in the source inventory. The catalog also identifies official install references and deferred or excluded entries. Third-party originals and their licenses are preserved.
- [MCP](docs/MCP.md): 13 entries with sources, transports, and requirements. Enter tokens through the client's secure settings, never in chat or Git.
- [Qeron agent profiles](https://github.com/QXIKmIJ/Qeron-Agents-instructions/releases): QGENT, Qchat, Qmed, and Qshort are versioned separately, not copied into Skills Stack.
- [Changelog](CHANGELOG.md).

Setup cannot grant access the client does not provide. If a capability is unavailable or needs manual approval, Setup gives a concrete step and verifies the result after you act. QGENT R-2.2.4 and later can invoke Setup to update an installed stack. A full installation also invokes [Qeron Knowledge Setup](https://github.com/QXIKmIJ/Qeron-Knowledge-Base) unless you opt out.

## Attribution and licenses

Qeron Stack was assembled by QXIK_mIJ. The repository's [Apache 2.0 license](LICENSE) does not override licenses stated in individual files. Third-party components retain their licenses and attribution; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
