# W7S Cloud Action Decisions

## 2026-12-16: Name the Reusable Action for Its Function

The public Action repository is `w7s-io/w7s-deploy`. Workflows use `w7s-io/w7s-deploy@v1`, which describes its deployment function and remains valid independently of the W7S runtime domain.

## 2026-08-30: Application Identity Comes From The Leaf Manifest

The reusable action reads `name` from the selected working directory's `w7s.json`. It does not derive identity from a folder path or compare Git commits. Repository workflows decide when to invoke each deployment with GitHub `paths` filters.
