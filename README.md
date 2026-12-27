# Hunt Desk

A browser-only query builder for SOC analysts. Type a hostname, username, IP, hash or domain, pick what you are looking for, and copy a ready query for:

| Platform | Language |
|---|---|
| Microsoft Defender XDR (Advanced Hunting) / Microsoft Sentinel | KQL |
| Palo Alto Cortex XDR | XQL |
| CrowdStrike Falcon NG-SIEM / LogScale | CQL |
| OpenSearch (ECS / Winlogbeat field names) | PPL |
| Harrier EDR (ECS + Sysmon field names) | Kibana KQL |

**Live page:** https://ikarageo76.github.io/hunt-desk/

## What it does

- **Event ID lookup:** type a Windows Security, Sysmon, System, PowerShell, Defender, Task Scheduler, WMI, RDP, BITS, WinRM or AppLocker event ID (`4625`, `sysmon 10`, `4624, 4672`), a keyword (`kerberos`) or a technique (`T1003.001`). Each of the 108 events shows what it means, what to check, when it is usually benign, the attacks it can point to, where it sits in the Cyber Kill Chain, and the MITRE ATT&CK techniques with their typical previous and next moves. One click loads a matching hunt or copies a query to find the raw event in OpenSearch, Sentinel or Cortex. Press `/` to jump to it.
- **Latest threats:** multi-step hunts for current campaigns. In each one the input marked **Key** is the value that pins the attack; leave it empty to sweep for the pattern.
  - **ClickFix / FileFix:** commands pasted into Win+R (RunMRU), explorer.exe or a browser launching scripts with lure traits, payload download.
  - **ARTEX (agentic AI attack framework):** web or app servers spawning shells, SQL Server `xp_cmdshell`, new web shells, machine-speed failed logon bursts, Chisel/SoftEther tunnels, published infrastructure IPs and the AdaptixC2 hash.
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
3. Pick the platform tab (or **All four**), adjust if needed, copy, paste into the console.

## Caveats

Field names follow the vendors' public schemas. Tenants differ by licensing and collection settings, so test each template once per environment. Known gaps:

- **Cortex logons** filter the Windows Security event log message and need that log collected.
- **Cortex domain lookups** use `action_external_hostname`; tenants collecting DNS may prefer `dns_query_name`.
- **CrowdStrike network events** do not carry user or process. Pivot on `ContextProcessId` to `TargetProcessId` in `ProcessRollup2`.
- **CrowdStrike file activity** matches events ending in `Written`.
- **OpenSearch** queries use ECS field names (`host.name`, `process.command_line`, `event.code`) as written by Winlogbeat or Elastic Agent; set your index pattern under Environment. Wazuh indexes use `data.win.*` instead. Library and threat hunts use the PPL `regex` command, which needs OpenSearch 3.0 or later.
- **Harrier EDR** queries are Kibana Query Language filters (`field: value`, `and` / `or` / `not`, `*` wildcards), not Microsoft Kusto. They search the `events` index (Sysmon and Windows events). Harrier watches one PC, so hostname inputs are ignored, and it has no count-per stage. Kibana KQL has no regex, so library and threat hunts are converted to wildcard lists and can be slightly broader. **Open in Harrier** opens the query in your console with the index and time range set; change the console address under Environment (default `http://127.0.0.1:8787`).
- **Event ID cards** give the usual reading of each event. Previous and next moves are common attacker paths, not a fixed order.
- Hunt thresholds and patterns are starting points. Tune with per-client allowlists.

## Hosting your own copy

1. Fork or create a public repo and upload `index.html`.
2. Settings → Pages → Deploy from a branch → `main` / root → Save.
3. The page is live at `https://<your-username>.github.io/<repo>/` within a couple of minutes.

## License

MIT. See [LICENSE](LICENSE).

## Install on a tablet or phone

Hunt Desk is an installable web app (PWA). Open the GitHub Pages link, then:

- **iPad / iPhone (Safari):** Share → *Add to Home Screen*
- **Android (Chrome):** menu ⋮ → *Install app* (or *Add to Home screen*)

It opens full-screen with its own icon and works offline after the first visit. When you change `index.html`, bump `VERSION` in `sw.js` so installed copies pick up the update.
