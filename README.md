# Microsoft Sentinel

Defensive security portfolio focused on KQL analytics, threat hunting and incident investigation using Microsoft Sentinel and Microsoft Defender XDR.

**Status:** Initial documentation. No tested queries or production-ready rules are claimed.

## Objectives

- Develop behavioral KQL queries using documented telemetry.
- Distinguish hunting queries from scheduled analytics.
- Document prerequisites, false positives and blind spots.
- Validate in authorized environments using safe data.

## Repository layout

| Path | Purpose |
|---|---|
| [analytics-rules](analytics-rules/README.md) | Planned scheduled analytics |
| [hunting-queries](hunting-queries/README.md) | Hypothesis-driven searches |
| [investigation](investigation/README.md) | Investigation guidance |
| [test-data](test-data/README.md) | Safe test data |
| [docs](docs/query-template.md) | Query documentation template |

Sentinel and Defender XDR schemas are not interchangeable. Verify tables, connectors and fields for the target environment.

## Roadmap

- [ ] Publish initial endpoint and identity queries
- [ ] Add positive and negative test scenarios
- [ ] Validate queries on authorized telemetry
- [ ] Document tuning and residual limitations

## References

- [Microsoft Sentinel](https://learn.microsoft.com/azure/sentinel/)
- [Kusto Query Language](https://learn.microsoft.com/kusto/query/)
- [MITRE ATT&CK](https://attack.mitre.org/)

No customer data, proprietary rules, credentials or confidential logs.
