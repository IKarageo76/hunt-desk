# Hunt Desk

A browser-only query builder for SOC analysts. Type a hostname, username, IP, hash or domain, pick what you are looking for, and copy a ready query for:

| Platform | Language |
|---|---|
| Microsoft Defender XDR (Advanced Hunting) / Microsoft Sentinel | KQL |
| Palo Alto Cortex XDR | XQL |
| CrowdStrike Falcon NG-SIEM / LogScale | CQL |

**Live page:** https://ikarageo76.github.io/hunt-desk/

## What it does

- **Entity pivots:** process activity, network connections, domain/URL lookups, file activity, logons, registry changes, hash prevalence, "which hosts did this user log on to", "which hosts talked to this IP", children of a process.
- **Detection hunts:** 26 common MSSP use cases mapped to MITRE ATT&CK (encoded PowerShell, Office spawning shells, LSASS dumping, Mimikatz, shadow copy deletion, PsExec, RMM tools, tunneling, rclone/MEGA exfil, cryptominers and more), optionally scoped to a host or user.
- **Refine:** count per host/user/process/IP with first and last seen, failed logons only, exact matching, exclusion lists.
- **Environment settings:** default lookback, row limit, `Timestamp` (Defender portal) vs `TimeGenerated` (Sentinel), Cortex dataset name, CrowdStrike OS filter, always-exclude lists for scanners, RMM and service accounts.
- **Writing help:** editable output, next-stage suggestions on a new line, field and function completion (Tab accepts), per-platform lint tips, clickable field reference.
- **Snippets:** save your own queries with `{{host}}`, `{{user}}`, `{{ip}}`, `{{hash}}`, `{{domain}}`, `{{process}}`, `{{lookback}}` placeholders that fill from the entity boxes.

## Privacy and security

- **Single static file.** No backend, no build step, no dependencies, no analytics.
- **No network access.** A Content-Security-Policy in `index.html` blocks all outbound requests (`connect-src 'none'`, `default-src 'none'`). The page makes no requests of its own, and the policy means it cannot make any. You can confirm this in the browser's Network tab.
- **What is stored:** only environment settings and saved snippets, in the browser's `localStorage`. Entity values (hosts, users, IPs, hashes) are never stored.
- **Works offline:** open `index.html` directly from disk if outside sites are blocked.

Do not commit client names, tenant IDs or internal hostnames to a public fork.

## Using it

1. Pick a scenario.
2. Fill the entities you have. Separate multiple values with commas or new lines. `DOMAIN\` and `@domain` are stripped from usernames.
3. Pick the platform tab (or **All three**), adjust if needed, copy, paste into the console.

## Caveats

Field names follow the vendors' public schemas. Tenants differ by licensing and collection settings, so test each template once per environment. Known gaps:

- **Cortex logons** filter the Windows Security event log message and need that log collected.
- **Cortex domain lookups** use `action_external_hostname`; tenants collecting DNS may prefer `dns_query_name`.
- **CrowdStrike network events** do not carry user or process. Pivot on `ContextProcessId` to `TargetProcessId` in `ProcessRollup2`.
- **CrowdStrike file activity** matches events ending in `Written`.
- Hunt thresholds and patterns are starting points. Tune with per-client allowlists.

## Hosting your own copy

1. Fork or create a public repo and upload `index.html`.
2. Settings → Pages → Deploy from a branch → `main` / root → Save.
3. The page is live at `https://<your-username>.github.io/<repo>/` within a couple of minutes.

## License

MIT. See [LICENSE](LICENSE).
