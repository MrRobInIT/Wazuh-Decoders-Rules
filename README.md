# Wazuh-Decoders-Rules

Detection content for UniFi network devices, including gateway, switch, and access-point events.

> [!IMPORTANT]
> The existing XML files are **Wazuh 4.x legacy assets**. Wazuh 5.0.0 replaces the XML ruleset with WCS-normalizing YAML decoders and indexer-side Sigma-based rules and detectors. Do not copy these files into a Wazuh 5.x manager. Native 5.x assets have not yet been exported and validated for this repository.

## Compatibility

| Version | Status |
|---|---|
| 4.14.3 | Historical validation stated in local_decoder.xml and local_rules.xml for the CEF implementation; test artifacts not packaged. |
| 4.14.x | Device-oriented XML implementation and historical dashboard supplements; not all event types have documented tests. |
| 5.0.0 | Documentation and baseline capture plan only; no production-ready 5.x content in this repository yet. |

## Repository layout

| Path | Purpose |
|---|---|
| [decoders/local_decoder.xml](decoders/local_decoder.xml) | Legacy CEF parsing using unifi-custom. |
| [rules/local_rules.xml](rules/local_rules.xml) | Legacy CEF base, test, admin and threat rules. |
| [decoders/unifi_decoders.xml](decoders/unifi_decoders.xml) | Alternative legacy gateway/switch/AP syslog parsers. |
| [rules/unifi_rules.xml](rules/unifi_rules.xml) | Alternative legacy network-device detection and correlation rules. |
| [docs/legacy-rule-mapping.md](docs/legacy-rule-mapping.md) | Rule collisions, dependencies and migration backlog. |
| [docs/baseline-capture.md](docs/baseline-capture.md) | Read-only inventory and safe capture of working 5.0 assets. |
| [docs/validation.md](docs/validation.md) | Regression tests and release gates. |

The two legacy implementations are alternatives, not a tested combined ruleset. The [companion Wazuh-Dashboard repository](https://github.com/MrRobInIT/Wazuh-Dashboard) relies on a separate upstream evangress decoder/rule set; do not mix rule IDs or assume decoder names match.

## Wazuh 5.x target workflow

1. Capture the existing integration, Custom space decoders, root decoder, rules, category, detector settings, and any correlation monitors. Do not overwrite a working integration.
2. Verify whether the Standard space already supports the source; avoid duplicate ingestion.
3. Normalize new or missing CEF content into Wazuh Common Schema fields. Develop in Draft, promote to Test, run Log test with the correct integration selected, and promote only verified content to Custom.
4. Confirm the detector uses the intended category's `wazuh-events-v5-*` stream, rule selection, space and schedule. Verify `wazuh-findings-v5-*` independently.
5. Replace frequency/timeframe correlations with reviewed Alerting monitors as needed; verify scope and time window. Configure notifications/active response independently only after review.

See the official [Wazuh 5.0 release notes](https://documentation.wazuh.com/current/release-notes/release-5-0-0.html), [detection workflow](https://documentation.wazuh.com/current/user-manual/data-analysis/detection-workflow.html), and [migration guide](https://documentation.wazuh.com/current/migration-guide/index.html).

## Contribution and safety

Use sanitized test logs and actual version-specific test evidence. Never commit private logs, credentials, API tokens, real addresses, MACs, device aliases or unredacted exports. Do not enable active response, send notifications, restart the manager, or deploy imported content as part of a documentation-only change.

A license has not been established for the project as a whole. Preserve attribution and existing notices; review applicable upstream license terms before reuse or redistribution.
