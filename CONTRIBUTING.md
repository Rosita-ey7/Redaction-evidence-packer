# Contributing

## Scope

Keep this project generic and reusable. Do not add CalmOS product internals, tenant-specific logic, or proprietary workflow/runtime code.

## Development

```bash
python -m unittest discover -s tests -v
```

## Contribution rules

- Prefer deterministic redaction behavior over heuristics that vary by environment
- Do not include real secrets, personal paths, or user-identifying data in tests or examples
- Keep the public API small and stable
- Add tests for every behavior change
