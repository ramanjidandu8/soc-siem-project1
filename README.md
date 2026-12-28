# SOC & SIEM — Threat Hunting & Incident Response with Wazuh

A home-lab project where I built a working Security Operations Centre (SOC) on a single MacBook: a Wazuh SIEM, a monitored Linux endpoint, two simulated attacks, and proof that the SIEM detected them.

*Author:** Ramanjaneyulu Dandu

---

## Objective

Set up a SIEM, feed it logs from a real machine, run attacks against that machine, and show the SIEM detected and classified them. Everything runs locally inside one laptop — no external network is ever touched, and the only machine attacked is a Debian VM I own.

## Lab setup

- **SIEM:** Wazuh 4.9.0 (indexer, manager, dashboard) running in Docker on an Apple Silicon MacBook.
- **Endpoint (victim):** Debian GNU/Linux 13 VM (ARM64), monitored by the Wazuh agent `debianvictim`.
- **Attacker tooling:** Hydra for the brute-force attack; fail2ban on the Debian box for automated response.

**Flow:** Debian generates logs → the Wazuh agent ships them to the manager → an attack is run against Debian → the SIEM raises alerts → the alerts are reviewed and responded to.

## What I did

1. Deployed the Wazuh single-node stack with Docker Compose.
2. Connected the Debian endpoint with the Wazuh agent (log ingestion confirmed).
3. Ran a **brute-force attack** — Hydra against SSH with 20 password attempts.
4. Ran a **privilege-escalation attack** — failed-then-successful `sudo` to root.
5. Reviewed the detections and wrote an incident-response playbook.

## Results

The SIEM detected and classified both attacks, mapped to MITRE ATT&CK:

- **Brute force** → rule 5710, MITRE **T1110.001 (Password Guessing)**
- **Privilege escalation** → Sudo / Valid Accounts techniques
- 268 total alerts, including **62 authentication failures** and 4 authentication successes.

## Challenge solved

Wazuh's Intel-built images crashed in a loop on the Apple (ARM) chip (QEMU segmentation fault in `wazuh-modulesd`). I fixed it by switching Docker to **Apple Virtualization framework with Rosetta**, and by correcting certificate permissions.

## Full report

The complete write-up, with screenshots, is in this repository:
**SOC_SIEM_Report_Ramanjaneyulu_Dandu.pdf**
