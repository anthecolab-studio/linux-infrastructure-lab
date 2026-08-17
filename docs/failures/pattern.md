# Failure Exercise Pattern

Salvaged from the original NVIDIA roadmap. This was the strongest element in that
document and carries over unchanged to the revised Linux + AI plan.

---

## The six-step log

For every failure you create or encounter, write down:

1. **Symptom**
2. **Hypothesis**
3. **Diagnostic command**
4. **Root cause**
5. **Correction**
6. **Prevention**

That is the whole pattern. Its value is that it maps almost exactly onto how
technical support and infrastructure interviews are scored: interviewers want to
hear a hypothesis before a command, and a prevention step after a fix.

---

## Why it works

- **Hypothesis before command** forces reasoning instead of command-guessing.
  Recruiters can tell the difference in thirty seconds.
- **Root cause separate from correction** stops you from confusing "it works now"
  with "I know why it broke."
- **Prevention** is the step that distinguishes an operator from a technician,
  and the one almost nobody writes down.
- **The log is the portfolio.** Fifty entries in a repo is evidence. A
  certificate is an assertion.

---

## Rules that keep it honest

- One entry per failure, written **while** troubleshooting, not after.
- No browser during the exercise. Man pages, `--help`, `/usr/share/doc`, and
  `journalctl` only. This doubles as RHCSA exam-condition practice.
- Snapshot the VM before every exercise. Break it for real, roll back after.
- If you cannot state a hypothesis before typing, that is the finding. Log it.
- If you cannot write a prevention step, the entry is not finished.

---

## Standing diagnostic order

Step 3 above says "diagnostic command." When there is no obvious starting point, work
this fixed sequence rather than changing things at random:

1. Is the configuration file correct? `cat`
2. Is the service running? `systemctl status`
3. What do the logs say? `journalctl`
4. Are ownership and permissions correct? `ls -l`
5. Is SELinux involved? `ls -Z`, `getenforce`
6. Is networking or the firewall involved? `ss`, `nmcli`, `firewall-cmd`
7. Will it persist after reboot?

This order is worth more than another fifty memorized command flags, and it doubles
as RHCSA exam technique.

**Step 7 is not optional.** Every exercise ends with a reboot and a re-verification.
Proxmox snapshots make this cheap. The habit matters because the exam grades the
final state of the system after reboot, not the commands used to get there.

---

## Failure inventory: Linux fundamentals

From the original document, for a disposable VM:

- a failed systemd service
- incorrect ownership
- a full filesystem
- a broken package repository
- an SSH permissions error
- an invalid `/etc/fstab` entry

---

## Extending it to the revised plan

The pattern is phase-agnostic. Suggested failures to manufacture as you go:

| Phase | Failures worth creating |
|---|---|
| Python | Dependency conflict, wrong virtualenv, unhandled API error, silent exception, timezone bug |
| Claude API / agents | Rate limit, malformed tool call, context overflow, eval regression, runaway retry loop |
| Docker / cloud | Image architecture mismatch, port conflict, volume permission error, IAM denial, unbounded cost |
| Observability / CI | Missing metric, alert that never fires, alert that always fires, failed pipeline stage, log with no correlation ID |
| Networking | Wrong VLAN tag, MTU mismatch, DNS resolution failure, firewall rule ordering, bond that silently degrades |

---

## Entry template

```markdown
### [YYYY-MM-DD] Short title

**Environment:** (host, guest, distro, versions)

**1. Symptom**
What was observed. Exact error text if any.

**2. Hypothesis**
What I thought was wrong, before running anything.

**3. Diagnostic command(s)**
What I ran, and what it returned.

**4. Root cause**
What was actually wrong, and why it produced that symptom.

**5. Correction**
What fixed it. Exact commands or config changes.

**6. Prevention**
What would stop this from recurring: config, monitoring, check, or habit.

**Time to resolve:** (track this — it is the number that improves)

**Interview version:** (two sentences, how you would tell this story out loud)
```

---

## Two additions worth making

**Time to resolve.** Log it every time. Watching that number drop across fifty
entries is the clearest evidence of progress you will have, and it is a concrete
answer to "how do you know you have improved."

**Interview version.** A two-sentence spoken retelling, written while the detail
is fresh. Six months later you will have a stock of real troubleshooting stories
ready to tell, instead of trying to reconstruct them the night before.
