---
name: wa-draft
description: 按大纲撰写草稿，登记论断并关联作者素材，通过文本检查。作品处于 draft 阶段时使用。
---

# wa-draft：草稿（Draft）

## 步骤

1. 运行 `wa-cli context <单元> --json`，只依据上下文包（Context Pack）中的写作简报（Brief）、大纲（Outline）、素材（Source）摘录与规范写作。
2. 写正文前看上下文包中的 `brief.voice`（口吻（Voice），作者想要的语气、人称与口语程度，可能包含谁在说、什么场合、为什么现在说）、`norms.style`（文风）与 `norms.rules` 中 tone-patterns、tone-density 的参数（句式套路（Formulaic Pattern）的模式表、连接词表与腔调密度（Tone Density）的阈值）：按口吻与来由写，避开模式表里的套路句式；`brief.voice` 没有写的来由不要替作者编造场景，每段只为回应问题、推进判断或给证据。
3. 写好正文后用 `wa-cli draft write <单元> --file <文件> --json` 写入。作者改过正文时（`draft.human-edited`），先运行 `wa-cli diff <单元> --json` 看作者的修改，基于作者的版本修改，再用 `--base <diff 输出的 base>` 写入；作者的编辑优先。
4. 亲历、观点、案例与数据都要登记为论断（Claim）并关联作者素材：`wa-cli claim add <单元> --kind <experience|opinion|case|data|fact> --text <句子> --sources <素材 id> --json`；用 `wa-cli claim list <单元> --json` 查看，`wa-cli claim set` 修正关联。版本号与 API 说法关联 reference 类型的素材。选类型时：亲历、观点、案例与作者自己的数据用 experience、opinion、case、data 并关联作者素材，外部事实数据用 fact 并关联 reference 素材；关联了素材的 fact 论断可覆盖文本检查的数据候选，但不覆盖亲历候选。
5. 运行 `wa-cli lint <单元> --json` 做文本检查（Lint），按发现项（Finding）的 message 修改正文后重新写入，直到没有 error 级发现项。不要自己写 lint-ignore 单处豁免（Inline Waiver）：只有作者写入的豁免生效。
6. 去 AI 腔自查：文本检查没有 error 后，先逐段问一句「这段是谁、在什么场合、为什么说？」——没有来由或删掉不影响理解的句子删掉（作者没给的来由不要编造场景）；再逐项看 tone-patterns 与 tone-density 的 warning 级发现项，按 message 改写正文后重新 draft write 并再次 lint。改不掉、或看起来是作者本来的说法的，留着交给作者决定，不要为了消掉 warning 把句子改得更绕，也不要自己写 lint-ignore。
7. 草稿阶段的必需产物含 marketing 时（如 wechat-marketing 文体），写齐营销要素（Marketing Elements）：用 `wa-cli marketing set <单元> --headline <id> --headline-text <标题> --json` 写入至少两个标题候选（Headline Candidates），用 `--digest`、`--opening` 与 `--cta` 写入文章摘要（Digest）、开头钩子（Hook）与行动号召（CTA）；`wa-cli marketing show <单元> --json` 列出仍缺的要素。然后运行 `wa-cli marketing ask <单元> --recommend <候选 id> --rationale <理由> --json` 把候选登记为标题决策，请作者选定。
8. 运行 `wa-cli advance <单元> --json` 进入审稿。

## 会话协议（可执行模板）

把下面的模板复制进会话的 shell，之后按步骤逐条运行：失败即停，读诊断（Diagnostic）的 next 修复后重试；绝不 `|| true`、管道或输出重定向吞掉失败（shell 层吞错对状态机不可见，只能事后靠 stale 暴露）。

```bash
set -euo pipefail
wa() { local out; out=$(wa-cli "$@") || { printf '%s\n' "$out" >&2; return 1; }; printf '%s\n' "$out"; }
wa next --json   # 示例：每步先看下一步；把 wa 后面换成当前步骤的 wa-cli 命令与参数
```

经 harness 提问工具得到作者的决定后，同步回写决策队列（Decision Queue）保住审计链：先用 `wa-cli decision add --question <问题> --unit <单元> --json` 登记问题，作者答复后用 `wa-cli decide <决策 id> --option <选项> --answer <答复> --confirmation <作者原话摘要> --json` 记录决定；不要只在对话里问完就往下走。

## 必须停下来问作者

- 正文需要作者的亲历、数据或观点而素材里没有时，向作者要素材，不要编造。
- 来由只写作者给出的说法；正文缺场景或来由时向作者要，不要替作者编造。
- 文本检查的发现项确属作者有意为之时，请作者在正文中写豁免并说明理由。
- 自查后剩下的 tone-patterns 与 tone-density 发现项改还是保留，由作者决定；作者要保留 tone-patterns 的命中时，由作者自己在正文写单处豁免；tone-density 是全文级发现项，不能单处豁免：作者要保留时，由作者自己在 config.yaml 的 rules.tone-density 中放宽阈值，或在 waivers 中写规则级豁免（Waiver），Agent 不替作者改。
- 标题由作者选定：把标题决策交给作者，按作者的选择运行 `wa-cli decide <决策 id> --option <选项 id> --confirmation <作者原话摘要> --json`，不要替作者选。
