# Wazuh 5.0 detection regression plan

**Status:** plan only. No fresh execution results or deployable Wazuh 5.0 rule assets are supplied. Capture the current working baseline before any promotion.

## Test workflow

1. Inventory Custom and Standard spaces, root decoder, enabled integrations and detector schedules; look for duplicate decoding.
2. Use Ruleset management > Log test in Test space with the correct integration selected under Detection. Confirm the normalized WCS output and expected selected-rule matches. Without an integration selected, Log test skips detection.
3. Test benign and malformed logs as well as positives. No live malicious traffic is necessary; use sanitized fixtures or safe representative events, and do not trigger real active response.
4. Only after review, promote content to Custom. Detectors are managed separately; confirm the selected rules, data source, schedule and space.
5. Verify real events in their category's `wazuh-events-v5-*` stream and the intended findings in `wazuh-findings-v5-*` after the detector runs. Use `wazuh.event.id` to connect evidence and check duplicate handling.
6. Only under separate approval, test notifications and correlation monitors with controlled inputs. Disable outbound actions during isolated testing.

## Regression matrix

| Case | Expected behavior | Status |
|---|---|---|
| Firewall block | Source/destination, transport, block action and policy normalized; intended finding if detection configured | Pending capture |
| Firewall allow | Distinguish allow from block; no false block detection | Pending |
| Admin access | Correct identity, action and source, intended detection if configured | Pending capture |
| Admin auth failure | Failure distinguished from success; expected finding | Pending |
| Wi-Fi client connect | Correct event type, client and network, no disconnect match | Pending |
| Wi-Fi client disconnect | Correct event type; no connect match | Pending |
| Wired client activity | Correct event classification | Pending |
| IDS/IPS | Correct threat event, identity and intended finding | Pending |
| Geographic block | Normalize policy and action; expected finding only if defined | Pending |
| VPN successful/failed | Correct outcome and user/client identity | Pending |
| Non-UniFi log | Does not match the UniFi integration | Pending |
| CEF missing/escaped keys | No misleading client, policy or port values; graceful handling | Pending |
| Correlation | Below, at and above threshold; distinct client/device and window boundary | Pending |
| Dashboard | Scoped event and finding counts match indexer evidence | Pending |

Record test ID, date, Wazuh and UniFi version, repository revision, sanitized input, expected WCS fields/types, actual output, integration/category/space, rule ID/title/severity, detector interval, expected and actual findings and pass/fail. Store original production evidence privately.

## Release and rollback gates

- Every claimed supported detection must have a passing positive and relevant negative test. Mark untested capabilities explicitly.
- Compare against the captured pre-change integration/rules/detector and preserve its private backup. Test new content in Draft/Test, not production.
- If a promotion fails, stop or revert only newly introduced detectors/monitors and restore reviewed previous content through supported ruleset management; validate collection and prior detections after rollback. Do not remove production streams or restore a 4.x manager configuration over 5.0.
- Only publish sanitized definitions after review. A passing Log test is not a substitute for end-to-end ingestion and scheduled detector validation.

References: [Wazuh detection workflow](https://documentation.wazuh.com/current/user-manual/data-analysis/detection-workflow.html), [Log test](https://documentation.wazuh.com/current/user-manual/capabilities/log-data-collection/log-data-analysis.html), [detectors](https://documentation.wazuh.com/current/user-manual/data-analysis/detectors.html).
