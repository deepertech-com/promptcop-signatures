# PromptCop Signatures

Community-maintained prompt-injection signature repository for PromptCop.

This repository stores detection patterns, metadata, test samples and contribution rules. It intentionally does not contain service code.

## Structure

- `signatures/`: approved signatures grouped by category.
- `samples/`: safe and malicious samples for regression testing.
- `schemas/`: JSON schemas for signature files.
- `CONTRIBUTING.md`: contribution and privacy rules.

## Signature versioning

Signature releases should use date-based versions, for example:

```text
signatures-2026.07.03
```

Each signature must include source, severity, description, tags and review metadata.
