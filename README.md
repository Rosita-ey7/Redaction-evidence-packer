# CalmOS Evidence Packer

![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)
![MIT License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-early--stage-orange)

`calmos-evidence-packer` is a small Python library for building redacted evidence bundles from logs, config snapshots, and workflow/runtime summaries.

The package was extracted from CalmOS support-redaction work and rewritten as a standalone library so it can be reused outside the product.

Courtesy of CalmOS.

## What it does

- Recursively redacts sensitive values from nested dict/list payloads
- Removes high-risk keys such as `token`, `secret`, `password`, `vault`, and local file paths
- Minimizes workflow references down to safe IDs
- Produces structured evidence bundles with timestamps and bundle IDs
- Validates evidence bundle shape before export or ingestion

## Install

```bash
pip install -e .
```

## Quick example

```python
from evidence_packer import build_evidence_bundle

bundle = build_evidence_bundle(
    issue_summary="Connector refresh keeps failing after token rotation.",
    issue_class="connector_state",
    runtime_health={"status": "degraded", "detail": "oauth refresh failed"},
    connector_state={
        "provider": "google",
        "refresh_token": "super-secret-refresh-token",
        "token_path": r"C:\workspace\secrets\oauth.json",
    },
    workflow_refs=[
        {
            "workflow_id": "wf_123",
            "activation_id": "act_123",
            "pack_id": "pack_123",
            "workflow_path": r"C:\workspace\flows\wf_123.json",
        }
    ],
)

print(bundle["connector_state"])
# {"provider": "google"}

print(bundle["workflow_refs"])
# [{"workflow_id": "wf_123", "activation_id": "act_123", "pack_id": "pack_123"}]
```

## Public API

- `redact_scalar(value)`
- `redact_mapping(payload)`
- `redact_workflow_refs(rows)`
- `build_evidence_bundle(...)`
- `validate_evidence_bundle(payload)`

## Scope

This package intentionally stays generic. It does not depend on CalmOS runtime code, ticket storage, or any product-specific database logic.

## Repository layout

- `evidence_packer/redaction.py` - recursive redaction helpers
- `evidence_packer/bundles.py` - evidence bundle builder
- `evidence_packer/contracts.py` - lightweight schema validation
- `tests/` - stock-Python `unittest` coverage

## License

MIT
