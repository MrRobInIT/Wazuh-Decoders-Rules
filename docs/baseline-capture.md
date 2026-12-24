# M8R-WAZUH-001 — capture the Wazuh 5.0 baseline

**Status: pending operator capture.** This is a read-only inventory plan, not a configuration import or a backup/restore execution. The historical XML is not a substitute for the working production 5.0 content.

## Capture checklist

- [ ] Record manager, indexer, dashboard, collector agent versions and UniFi firmware/application versions.
- [ ] Verify rsyslog is writing the configured CEF log and the agent is reading it; record the receiving protocol and port, sender restriction, path, and log rotation.
- [ ] In Ruleset management, inspect Custom space and identify every active UniFi integration, category, enabled state, decoder order, root decoder and dependencies. Inspect Standard space for overlapping integrations.
- [ ] Save exact YAML source for the integration's decoders and rules from their editors or the supported export interface, including integration metadata and KVDBs/filters if present. Do not guess undocumented API endpoints or modify the editors. If an object cannot be exported, record its visible settings and mark it incomplete.
- [ ] Record detector name/ID, integration, space, category/data source, rule IDs, enabled state and schedule. Capture alerting monitors, trigger conditions and notification channel identifiers (not credentials) separately.
- [ ] Export existing dashboard saved objects with dependencies if available. If not, record them as absent.
- [ ] Capture one known firewall block and one admin-access example (source CEF, normalized fields, finding if expected), with identifiers and timestamps sufficient to match them privately.
- [ ] Verify backups are readable, checksum-protected and stored outside the public repository. Review redacted copies before committing to a branch.

## Read-only collection checks

On a Debian/Ubuntu all-in-one manager:

```bash
dpkg-query -W wazuh-manager wazuh-indexer wazuh-dashboard
systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard
```

On the collector (substitute the configured listener and file):

```bash
dpkg-query -W wazuh-agent
systemctl is-active rsyslog wazuh-agent
sudo ss -lunp | grep ':514'
sudo lsof /var/log/unifi/unifi.log
sudo grep -A 3 -B 2 'unifi.log' /var/ossec/etc/ossec.conf
```

The example `/var/ossec/etc/ossec.conf` refers to the agent; 5.0 uses `/etc/wazuh-manager` and `/var/wazuh-manager` for manager configuration and installation. This is not a reason to copy legacy XML rules into either path.

In the indexer Dev Tools console:

```http
GET _cat/health?v
GET _data_stream/wazuh-events-v5-*
GET _data_stream/wazuh-findings-v5-*
GET wazuh-events-v5-*/_field_caps?fields=@timestamp,event.code,event.action,wazuh.integration.name,wazuh.space.name,wazuh.protocol.location
```

Use a confirmed searchable field, scoped time range and actual integration/category to retrieve normalized events. Never search `event.original`; it is returned as source data but not indexed. Refer to the [companion runbook](https://github.com/MrRobInIT/Wazuh-Dashboard) for the example event query.

## Private evidence and versioning

Keep full backups on the authorized host or encrypted private storage. If exporting static files, record their SHA-256 sums (e.g., `sha256sum filename`) and test readability, without adding backup contents to this public repository. Retain the original migration backups separately. If the official 4.14 migration tool was not used, do not assume its export or reports exist; never run a migration import over a working server just to capture content.

For a future public `wazuh-5.x/` implementation, publish only reviewed, sanitized integration, decoder, rule, detector and monitor definitions. Accompany them with a manifest that lists exact platform versions, source revision, collection type, test evidence, and changes from the original. Do not commit credentials or private topology, identifiers or telemetry. Document environment-specific settings as placeholders.

Completion criteria: the working assets are saved privately, evidence can identify the same event across the pipeline, the required integration dependencies are documented, and the sanitized export is reviewed. This does not establish full detection coverage; run the [validation matrix](validation.md) next.
