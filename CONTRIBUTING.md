## HT Fork Management

This is a [Heiervang Technologies](https://github.com/heiervang-technologies) fork. See the [Fork Management Guide](https://github.com/orgs/heiervang-technologies/discussions/3) for full details.

### Branch conventions

- **`main`** — Upstream mirror. Only update via fast-forward from `upstream/main`. Never commit directly.
- **`ht`** — Default branch with all HT-specific changes. All PRs target `ht`.
- **Feature branches** — Create from `ht`, squash-merge back via PR.

### Sync workflow

```bash
git checkout main
git fetch upstream
git merge --ff-only upstream/main
git push origin main

git checkout ht
git rebase main
git push --force-with-lease origin ht
```

### Commit standards

- Conventional commits: `feat(<scope>): description`, `fix(<scope>): description`
- Linear history on `ht` — rebase, don't merge
- One commit per logical change — squash fix-up commits

For questions or discussion about this fork, use the [HT Discussions page](https://github.com/orgs/heiervang-technologies/discussions).

---

## Upstream Contributing

For non-fork-specific changes, follow the upstream project's contribution guidelines at [ashish0kumar/voxcii](https://github.com/ashish0kumar/voxcii).

PRs and issues are welcome.
