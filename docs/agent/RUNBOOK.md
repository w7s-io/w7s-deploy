# W7S Cloud Action Runbook

## Verification

```sh
node --check scripts/read-application-name.cjs
node --check scripts/write-usage-summary.cjs
node --check scripts/write-logs-summary.cjs
git diff --check
```

When verifying a usage warning, confirm both the GitHub Actions summary and any daily warning issue include the support and pricing guidance for higher limits.

Test manifest identity by running:

```sh
node scripts/read-application-name.cjs /path/to/deployable-folder
```

The command prints the normalized manifest name or nothing for a legacy manifest without `name`.
