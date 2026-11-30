# nrp-go-live-hostname

Executable run plan lighting up a new hostname for an already-deployed cluster app — explicit Cloudflare A record (wildcard DNS does not auto-cover new hosts), TLS via the *.noizu.com wildcard or a minted per-domain origin cert landed in .secrets/ + Infisical, ArgoCD repository-secret (3 keys) and Application wiring applied by hand, live HTTPS verification, and a go-live record naming the Terraform drift to reconcile.

## Install

**1. Clone — the repo root IS the skill directory, so this works directly:**

```bash
git clone https://github.com/the-robot-lives-skills/nrp-go-live-hostname ~/.claude/skills/nrp-go-live-hostname
```

**2. Copy:** copy this directory's contents into `~/.claude/skills/nrp-go-live-hostname/`.

**3. Plugin / marketplace:** aggregation of the `the-robot-lives-skills` organization
into a plugin/marketplace package is planned — no date promised.

---

*Mirror of a subtree in the-robot-lives/skills — development happens upstream; PRs here are absorbed via subtree pull.*
