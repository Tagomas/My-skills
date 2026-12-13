# MoneyPrinterTurbo Video

## Source review · 2026-12-13

[Official Skill and helper](https://github.com/harry0703/MoneyPrinterTurbo/tree/d2a6c3d8c96a98626b860bdf322c05ac0c416ab7/docs/skill) at `d2a6c3d8c96a98626b860bdf322c05ac0c416ab7`. The upstream metadata reports version 1.3.2. This directory preserves `SKILL.md`, `mpt_agent.py` and the [MIT license](LICENSE) from the repository root. The helper downloads the application separately from upstream main, so the application version can change independently.

## Scope and dependencies

Use for topic or script to narrated video workflows. Hand off website interactions to the site's motion skills. This skill does not provide identity-preserving dance replacement.

- Included here: instructions, Python helper and license.
- External: macOS or Windows, terminal, filesystem access, network, uv, Python 3.11 and the application's dependencies. The helper defaults to a MoneyPrinterTurbo folder under the user's home directory.
- External services vary by configuration. Confirm the chosen provider, costs, output directory and data sharing before execution. Keep API keys, local config and media out of Git.
- Optional: user-provided footage and audio.

## Verification

Source review only. Application setup, credentials, rendering, and agent discovery remain unverified. For a future smoke test, use a brief non-sensitive topic with approved providers and check that the reported MP4 plays with synchronized audio and captions. For updates, compare both upstream files and the license at one commit.
