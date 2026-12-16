# fapolicyd Application-Control Bypass — BOSS GNU/Linux

> Authorized bug-bounty research on C-DAC's BOSS GNU/Linux (Anveshana / Anika builds).
> Reported to C-DAC through the official SSM bug-bounty portal.

An application-allowlisting bypass in `fapolicyd`: the daemon ships in **enforcing** mode but with its interpreted-language rules commented out, so an unprivileged user can run arbitrary code through the trusted interpreters already on the system — the exact outcome the control exists to prevent.

---

## TL;DR

- **Target:** BOSS GNU/Linux, `fapolicyd` in enforcing mode (`permissive=0`)
- **Class:** Security-control bypass → unprivileged arbitrary code execution
- **Root cause:** Interpreter content rules (python, perl, shellscript, ruby, php, lua) shipped **commented out**
- **Impact:** Any `uid=1000` user executes code inline through trusted `/usr/bin` interpreters; allowlisting defeated for the most common post-exploitation case
- **Severity:** Medium (control bypass; not a standalone privilege-boundary crossing)
- **Status:** Responsibly disclosed with remediation

---

## Background

BOSS is positioned as a hardened Linux for Indian government deployments. One of its advertised controls is `fapolicyd`, a daemon that enforces an allowlist of what is permitted to execute. The intent: even if an attacker lands as an unprivileged user and drops a binary or script into a writable directory, `fapolicyd` should refuse to run it.

That guarantee is only as strong as the ruleset behind it. This finding is about the ruleset.

## Expected behaviour

With `fapolicyd` enforcing, deny rules should cover user-writable paths (`$HOME`, `/tmp`, `/var/tmp`) and block execution of anything originating there — compiled or interpreted.

The compiled-binary case held. Dropping an ELF into a writable directory and running it was refused, as designed.

## The bypass

The interpreted-language path did not hold. BOSS ships the standard `fapolicyd` content rules for interpreters — python, perl, shellscript, ruby, php, lua — but **every one of them is commented out** in the shipped configuration. Enforcement was on; the rules that would constrain interpreters were never active.

The interpreters live in `/usr/bin` and are trusted, so they are allowed to execute. Nothing stops a trusted interpreter from reading attacker-controlled input and executing it inline. The allowlist checks **which binary runs**, not **what that binary is told to do**.

## Proof of concept

Confirmed live as an unprivileged user (`uid=1000`), inline, so nothing touches a file `fapolicyd` would inspect:

```bash
python3 -c 'import os; os.system("id")'
perl -e 'system("id")'
awk 'BEGIN{system("id")}'
bash -c 'id'
```

All four returned `uid=1000` output. Code executed with the control in enforcing mode.

Inline execution is the key. A `.py` file on disk would at least give the control something to inspect. By passing the payload on the command line, the only thing that executes from `fapolicyd`'s perspective is `/usr/bin/python3` — trusted — and the payload never exists as a file. Extending `os.system(...)` to a reverse-shell one-liner gives interactive access under the same conditions.

## Why it matters

Application control is sold as a containment layer: assume a foothold, stop the attacker from doing anything with it. This bypass removes that layer for the most common post-exploitation action — running a script or a one-liner. An attacker who phishes a user or exploits a service is not slowed down at all. Enforcing mode with the wrong ruleset reads as protected while offering no protection, which is worse than being honestly unprotected.

## Remediation

Uncomment and enable the interpreted-language content rules so interpreters are constrained the same way compiled binaries are. Interpreter rules must reason about the **target** of execution, not just the interpreter binary — that is the harder part and the reason these rules are easy to get wrong. The fix is a configuration change, not new code, which makes it low-risk to ship.

## Scope and honesty

I kept this finding to what I could prove.

- The bypass is a **foothold-amplifier**, not a full privilege-escalation chain. I did not build it into a root chain and do not claim one.
- Two further escalation ideas were ruled out rather than overstated: a symlink-redirect angle through `clamav-monitor.service` (root pre-owns the quarantine directory the attack needed) and an X11/zenity angle. Both are documented as hardening observations, not vulnerabilities.

## Concepts involved

How `fapolicyd` reasons about trust (binary identity, not behaviour) · why interpreters break allowlisting · why inline execution dodges file-based inspection · the gap between "enforcing" and "effective."

## Related work

A separate finding from the same engagement: an APT supply-chain weakness combining `Acquire::https::Verify-Host "false"` with plaintext HTTP repositories, which removes transport and host-verification defence-in-depth from package delivery.

---

*This research was conducted under an authorized bug-bounty program. The target is a system the program permits testing against. Published for educational and disclosure purposes.*
