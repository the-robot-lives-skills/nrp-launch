# nrp-coverage-campaign

Executable run plan raising an Elixir project's test coverage to a numeric goal via waves of partitioned test runs — campaign worktree off the target branch, partition test DBs cloned from a Liquibase-complete template (never ecto-created), baseline measure, per-wave test clusters measured at wave-merge points through the canonical coverage script, aggregate gate at the goal, and a user-gated land PR with a full campaign report.

## Install

**1. Clone — the repo root IS the skill directory, so this works directly:**

```bash
git clone https://github.com/the-robot-lives-skills/nrp-coverage-campaign ~/.claude/skills/nrp-coverage-campaign
```

**2. Copy:** copy this directory's contents into `~/.claude/skills/nrp-coverage-campaign/`.

**3. Plugin / marketplace:** aggregation of the `the-robot-lives-skills` organization
into a plugin/marketplace package is planned — no date promised.

---

*Mirror of a subtree in the-robot-lives/skills — development happens upstream; PRs here are absorbed via subtree pull.*
