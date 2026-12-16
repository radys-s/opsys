# Security policy

opsys can end processes on your machine, so its main security property is that
nothing outside a confirmed user action can do that. The Tauri app ships a
strict CSP, grants no shell, file-system or updater capabilities, renders text
only through `textContent`, and the `terminate` command itself refuses PIDs
that are not running or belong to protected system processes. A way to end or
launch a process without that confirmation is a vulnerability.

## Reporting a vulnerability

Please report privately through this repository's **Security → Report a
vulnerability** tab (GitHub private vulnerability reporting), not a public issue.
I aim to acknowledge within a few days and to fix or explain within 90 days.
