# Anchored Gate：远端证据采集器（WP-03）

本切片提供只读 GitHub REST 证据采集与确定性拒绝测试。它**不是**可信默认分支服务、签名证明或合并授权。

## 使用前提

Node >=22。调用方必须从可信宿主注入：
- `DCT_GITHUB_TOKEN`：只读 GitHub token；
- `DCT_REQUIRED_CHECKS`：JSON 字符串数组，例如 `["Trusted CI"]`；
- `DCT_TRUSTED_APP_IDS`：可信 GitHub App ID 的逗号分隔整数，例如 `15368`。

这些策略值不得从 PR checkout、PR 修改的 workflow、项目内 JSON 或 PR 描述读取。必须由独立可信服务/默认分支 workflow 管理。token 至少具备 Pull requests、Checks、Commit statuses 和 Administration 的只读权限。不得输出 token。

## 执行

```sh
DCT_GITHUB_TOKEN="$READ_ONLY_TOKEN" \
DCT_REQUIRED_CHECKS='["Trusted CI"]' \
DCT_TRUSTED_APP_IDS='15368' \
node scripts/anchored-gate.mjs --repo owner/name --pr 123
```

命令只 GET GitHub API，不 checkout、不执行 PR 代码、不写 GitHub。分页未完整读取（包括 reviews 返回满 100 条却缺少 Link header）、403、超时、字段缺失、SHA 漂移、检查失败/来源不可信、review 自批/旧 SHA、策略不可读均返回 BLOCKED。

## 当前策略范围

当前实现只接受可读取的 **classic branch protection**，且要求：
- base branch protected；
- enforce admins；
- 至少一个 PR approval，并 dismiss stale reviews；
- strict required checks，且每个 required check 绑定明确的 trusted App ID；外部 `DCT_REQUIRED_CHECKS` 必须与服务器端 contexts 完全一致，缺少、多余、重复或无效项均 BLOCKED；
- 禁止 force-push 和 branch deletion；
- 当前 PR head SHA 上对应可信 App 的 required check 全部成功；用服务器分配的 CheckRun ID 与 `started_at` 相互校验运行顺序；二者顺序冲突（例如旧排队运行晚于新运行启动）一律 BLOCKED，不猜测哪次运行更新；相同开始时间才以 ID 作确定性 tie-break；缺失/无效时间一律 BLOCKED，不能依赖 CheckRun 对象不存在的 `created_at` 字段；
- 至少一个非 PR 作者 reviewer 对当前 head SHA 的最新状态为 APPROVED。

每次评估还必须读取仓库与继承的 Rulesets（`GET /repos/{owner}/{repo}/rulesets?includes_parents=true`）并完整分页。当前版本尚未解释 ruleset target、enforcement、rules 与 bypass actors，因此**只要存在任一仓库/组织/企业继承 ruleset 就 BLOCKED**；Rulesets API 403、超时或分页不完整同样 BLOCKED。只有完整读取结果为空时才继续 classic branch protection 判定。后续若实现 Ruleset 支持，必须逐项解析目标分支、enforcement、bypass actors 和继承来源，不能把 rulesets 列表为空当作 branch protection。

## 结果语义

- `BLOCKED`：任何关键事实不可读或不满足。
- `REMOTE_POLICY_MATCHED_NOT_RELEASE_AUTHORIZED`：本次只读采集到的远端事实满足输入策略。
- 所有结果都固定 `releaseAuthorized: false`。当前 Node CLI 无法证明自身由可信默认分支身份执行，也不签名结果；因此不能单独作为 required check、merge gate 或生产发布授权。

## 当前仓库已知状态（2026-11-30）

此前读取 DCT main 分支元数据得到 `protected=false`、required-check enforcement `off`；详细 protection endpoint 对当前连接器仍返回 403。故当前真实状态为 **BLOCKED**。即使采集器和测试通过，也不能替代仓库管理员启用服务端保护与独立只读身份验证。

## 测试

```sh
node --test tests/anchored.test.mjs
npm test
npm run check
```
