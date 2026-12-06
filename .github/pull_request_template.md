<!--
  ⚠️ PR Title: must follow `<gitmoji> <type>(<scope>): <description> (ATA-<n>)` —
     same convention as commit messages (Conventional Commits + gitmoji).
     The Linear ID links this PR to its issue (also present in the branch name).

     Examples:
       ✨ feat(tunnel): add Cloudflare Tunnel for core (ATA-11)
       🔧 chore(dns): rename web record (ATA-19)

  Merge: "Create a merge commit" (no squash, no rebase), so the branch
  start and end stay visible in master. Only the repo owner merges.

  Delete the sections that don't apply. Keep the structure so reviewers
  can scan the PR in 30 seconds.
-->

## 📋 Summary

<!-- 1–3 bullets: WHAT this PR changes. Keep the "why" for Motivation if it's not obvious from the title. -->

-
-

## 🏷️ Type of change

<!-- Check one. If multiple apply, split into separate PRs. -->

- [ ] ✨ feat — new feature
- [ ] 🐛 fix — bug fix
- [ ] ♻️ refactor — code change that neither fixes a bug nor adds a feature
- [ ] 📝 docs — documentation only
- [ ] ✅ test — adding or correcting tests
- [ ] 🔧 chore — tooling, config, deps
- [ ] ⚡ perf — performance improvement
- [ ] 👷 ci — CI/CD changes only

## 🔗 Linear

- 📌 **Issue**: ATA-<n>
- 🧩 **Parent**: ATA-<n> <!-- if this is a sub-issue -->
- ⛓️ **Depends on**: <!-- producer PRs already merged in other repos, if any -->

## 💡 Motivation

<!-- Optional. Use this when the "why" is not obvious from the title. -->

## 🧪 Test plan

<!-- Run on the final head. Anything not run is "not verified". -->

- [ ] 🎨 `terraform fmt -check -recursive` — formatting correct
- [ ] ✅ `terraform validate` — valid
- [ ] 🧹 `tflint` — no errors
- [ ] 🔍 Local agent review — APPROVED

## 📊 Infrastructure impact

**Resources to create:**
-

**Resources to modify:**
-

**Resources to delete / replace:**
-

## 🔍 Terraform plan

<!-- Read-only `terraform plan`. Never `apply` before the owner approves this exact plan. Redact any secret values. -->

<details>
<summary>View Terraform plan</summary>

```terraform
# Paste terraform plan output here
```

</details>

**Plan summary:** ➕ Create: X · 🔄 Change: X · ➖ Destroy: X

## 🛡️ Security and data

<!-- Anything left unchecked is a blocker. -->

- [ ] 🔐 No secrets in the diff or branch history
- [ ] 🙈 No finance or knowledge-base data in code, fixtures, logs or this PR
- [ ] 🔑 Least privilege on new access rules, tokens and policies
- [ ] 🏗️ Every new external resource is declared in Terraform

## 👤 Human-only follow-ups

<!-- Actions only the repo owner can do (dashboards, secrets, `terraform apply`). Delete if none. -->

- [ ]

## ⚠️ Deviations

<!-- Differences from the issue's acceptance criteria, with the reason. Write "None" if there are none. -->
