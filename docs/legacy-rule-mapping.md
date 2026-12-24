# Legacy rule migration and compatibility

**Historical only.** Numeric IDs refer to XML implementations, not 5.0 rules. Migration status is pending until actual native content is captured.

## Alternatives and collisions

| Rule ID | Legacy CEF / upstream implementation | Device-oriented implementation |
|---|---|---|
| 100010 | local_rules.xml: generic CEF, level 3; companion dashboard's upstream parent: level 2 | Not the same ruleset |
| 100104 | Companion dashboard README: firewall block, level 7 | unifi_rules.xml: gateway authentication failure, level 8 |
| 100500 | Companion dashboard supplemental rule: client devices, level 3 | unifi_rules.xml: DPI allowed, level 3 |

Do not deploy the alternative rulesets together without reviewing dependencies and IDs. The dashboard's supplemental XML depends on upstream evangress content absent from this repository. The exact upstream revision/license has not been established.

## Static review risks

- `local_decoder.xml` matches a date-like program name with `^202` and maps `UNIFIdeviceIp` to srcip. This can fail with different syslog preprocessing and may confuse a device IP with a client source IP.
- `unifi_decoders.xml` assumes program and body prefixes and uses legacy regex/hierarchy syntax. Test real CEF versus non-CEF formats, escaping, missing and repeated keys, and whitespace before porting.
- Distinguish `connected` / `disconnected` and `associated` / `disassociated`; raw substring tests may overlap.
- Treat numeric 4.x levels as historical values. A high severity does not by itself trigger notification or active response in 5.x.
- Review compliance/MITRE mappings for actual detection semantics rather than copying labels blindly.

## Correlation backlog

| Rule | Historical condition | Replacement |
|---|---|---|
| 100105 | 5 gateway authentication failures / 300s, same source IP | Pending monitor |
| 100112 | 10 firewall blocks / 120s, same source IP | Pending monitor |
| 100203 | 3 port-down messages / 600s, same port | Pending monitor; scope by device and port |
| 100217 | 5 MAC-moved messages / 300s, same MAC | Pending monitor |
| 100303 | 5 client disconnects / 300s, same MAC | Pending monitor |
| 100307 | 5 client auth failures / 300s, same MAC | Pending monitor |

The thresholds above are values in the legacy XML, not proof of exact runtime firing behavior. Validate one below, at and above each threshold; include unrelated hosts/clients and a time-window boundary. The [official post-migration guidance](https://documentation.wazuh.com/current/migration-guide/post-migration-tasks.html) explains frequency-rule handling with separate Alerting monitors.

## Mapping register to complete

| Legacy ID | 5.x integration/category | 5.x rule UUID/title | Intended severity | Regression test | Status |
|---|---|---|---|---|---|
| 100010 | TBD | Event collection, no finding required solely for visibility | TBD | CEF parsing | Pending |
| 100104 (dashboard firewall variant) | TBD | TBD | TBD | Firewall block | Pending |
| 100104 (device-oriented auth variant) | TBD | TBD | TBD | Authentication failure | Pending |
| 100500 (dashboard client variant) | TBD | Event telemetry; finding only if justified | TBD | Connect/disconnect | Pending |
| 100500 (device-oriented DPI variant) | TBD | TBD | TBD | DPI allowed | Pending |

Expand this register for each retained rule, using captured identifiers rather than inventing them. Preserve alternate legacy implementations and explicit event semantics.
