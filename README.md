# Expensify bounty alerts

Every 5 minutes, a GitHub Action checks [Expensify/App](https://github.com/Expensify/App/issues?q=is%3Aopen+label%3A%22Help+Wanted%22) for open issues labeled `Help Wanted` (paid issues).

When it finds one it hasn't seen, it opens an issue here assigned to the repo owner, which triggers a GitHub email notification. Issue numbers already alerted on are kept in `seen.txt`.

- Run it now: Actions tab → "Check for new Expensify bounties" → Run workflow.
- Pause it: Actions tab → the workflow → "…" → Disable workflow.
