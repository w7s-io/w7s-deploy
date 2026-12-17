# W7S Cloud Action State

- The action supports independently deployed monorepo folders through `working-directory`.
- A leaf `w7s.json` `name` is validated and sent as `x-w7s-application`.
- Usage-only and logs-only checks run in the selected working directory and include the application identity.
- Usage warnings in GitHub Actions summaries and daily warning issues tell users to request higher limits at `support@w7s.io` and link to `https://w7s.io/docs/pricing/`.
- The official reusable Action is `w7s-io/w7s-deploy@v1`; it deploys applications to W7S without tying the product name to a hosting domain.
