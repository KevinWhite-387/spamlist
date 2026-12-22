# Contributing data to Spamlist

Thanks for helping keep the record useful. This repository only accepts **data submissions** from **approved contributors**. It is not the place for Spamlist source code, feature requests, or general support.

## Before you open a PR

1. **Have a Spamlist account** — register at https://spamlist.my/register (free).
2. **Apply for contributor access** at https://spamlist.my/dashboard/contributor. Include:
   - your website,
   - how you will use the data / what you will contribute,
   - your **GitHub username**.
3. Wait for an administrator to approve your application. You will see the status (and any note) on that page. Only the GitHub account whose username was approved may submit PRs.
4. Read https://spamlist.my/acceptable-use. Reports are public and must be evidence-backed, honest, and relevant to abuse.

Once approved you can also request a write-enabled Developer API key at https://spamlist.my/dashboard/keys (choose `abuse:write`). Read-only keys remain instant for everyone.

## Submitting via pull request

- Create a branch, then add **one new file** at:

  ```
  submissions/<your-lowercase-github-username>/<YYYY-MM-DD>-<slug>.json
  ```

  Examples: `submissions/octocat/2026-12-22-phishing-billing-portal.json`.
- Use [`templates/submission.example.json`](templates/submission.example.json) as the starting point. Required top-level keys: `schema_version` (`1`) and `submissions` (array of 1–25 report objects).
- Report fields: `target`, `category`, `severity`, `description`, optional `evidence` array, optional `observed_at` (ISO-8601, UTC recommended). See the table in [README.md](README.md#pr-submission-format). `source` is set automatically.
- Keep one file ≤ 256 KiB and at most 25 submissions per file. Do not put files deeper than `submissions/<username>/`; other paths are ignored.
- Open the PR **from the approved GitHub account**. The PR title should be `submission: <short description>` and the description should identify the website/operator and confirm the checklist below. The importer validates the folder username against the approved list; the administrator also checks that the PR author matches the folder.
- **Do not edit a file that is already merged.** Add a new file for further submissions. The importer treats merged files as immutable; edits after import are ignored (and duplicates would be skipped).
- Do not include API keys, passwords, private keys, other people's sensitive personal data, or unverifiable claims. Prefer public evidence URLs (screenshots, headers, logs) with a concise explanation.

## What happens after you open the PR

1. The **administrator reviews** the PR and the contributor's approval status. Unapproved authors will be closed without merge. Only the administrator merges.
2. On merge, the Spamlist sync job (about every 10 minutes) validates the file and imports each report:
   - reports are attributed to your Spamlist account and channel `github`;
   - each report lists immediately and is **post-moderated** (a moderator can later confirm or reject it);
   - entity risk score and report count recalculate automatically;
   - the public `data/` feed updates when the listed set changes.
3. If the file is invalid (bad schema, validation errors, too large), **the whole file is rejected atomically** — no partial import. The error is shown in the Spamlist admin console. Open a new PR with a corrected/new file (do not rewrite history).
4. You may see moderation notes or decisions in the Spamlist dashboard. Appeals against a listing are handled at https://spamlist.my/appeal, not via this repository.

## Data quality rules (short version)

- **Only report actual abuse** involving email addresses, IP addresses, or domains: phishing, malware, scam, spam, botnet, fraud, other. Include specific evidence and context.
- **No false or misleading reports**, no doxxing/harassment, no stolen data, no private credentials, no illegal content.
- **One target per submission object.** Multiple observations can be separate objects or reports — explain why in the description.
- **Don't submit already-cleared targets** unless you have new, different evidence; Spamlist does not auto-relist cleared entities.
- Reports that are spam, malicious, or simply poor quality may be rejected and repeated abuse can lead to contributor access being revoked (which also revokes active write keys).

## What not to open here

- Application source code, pull requests changing scripts/workflows or repository configuration (the repository is data-only).
- Security vulnerabilities: email **master@freedns.my** instead.
- Removal/appeal requests: use **https://spamlist.my/appeal** — do not open a PR to remove data; the admin console handles clearance and the next sync will drop it from the feed.
- Bulk commercial licensing: **master@freedns.my**.

## 中文要点

- 先注册 Spamlist → 在 https://spamlist.my/dashboard/contributor 申请贡献者权限（填网站、用途、GitHub 用户名）→ 管理员批准。
- 仅批准过的 GitHub 账号可提 PR；文件必须是 `submissions/<你的GitHub用户名>/<日期>-<slug>.json`（最多 25 条、≤256 KiB，模板见 `templates/submission.example.json`）。
- 管理员审核合并后服务器约 10 分钟内导入；导入后内容立即上架，之后管理员可确认/驳回；无效文件整文件拒绝；合并后的文件不可再改，请新建文件。
- 不接收源码、功能修改或清除请求；申诉走 https://spamlist.my/appeal；安全问题邮 master@freedns.my。
