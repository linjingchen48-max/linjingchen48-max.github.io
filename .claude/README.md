# 简历相关 Agent Skills

本目录装了两个互补的中文求职 skill：一个管**形式**（排版、模板、投递），一个管**实质**（内容、证据、防编造）。

## 已安装

### 1. ASu-skills — 以 plugin 方式安装

来源：<https://github.com/Hisn00w/ASu-skills>（MIT）

通过 `.claude/settings.json` 里的 `extraKnownMarketplaces` + `enabledPlugins` 声明，
Claude Code 会自行拉取，**不占本仓库体积**（上游带 13MB 图片资源）。

共 9 个入口，简历相关的三个：

| 命令 | 作用 |
| --- | --- |
| `/make-resume` | 18 套中文模板生成可编辑 HTML 简历，打印/导出 PDF 后仍可改 |
| `/great-resume` | 按目标岗位重写经历与项目描述、生成 HR 打招呼话术、指出证据缺口 |
| `/evidence-recap` | 把 AI 编程对话记录整理成可验证的项目证据链 |

其余：`/job-match`、`/job-apply`（浏览器自动填投递表单，提交前会停）、
`/interview`、`/offer`、`/contributor`、`/project-guide`。

> `/make-resume` 依赖插件根目录的 `assets/`、`scripts/`，所以必须整包安装，
> 不能只把单个 skill 目录拷出来用。

### 2. resume-jd-optimizer-cn — 以 skill 方式 vendor 在仓库内

来源：<https://github.com/coinluu/resume-jd-optimizer-cn>（MIT）
固定在上游 commit `114c85c`。

JD 驱动的中文简历优化，八步流程：
输入收集 → JD 解析 → 简历事实分析 → 证据映射 → 素材追问 →
定制简历生成 → HR/面试/真实性三重审查 → 交付。

产出定制简历 + ATS 纯文本版 + 面试追问题。内置硬规则：
信息分 `已确认` / `待确认` / `模型推断`，只有 `已确认` 能进最终简历；
不堆关键词，每条重写经历都要经得起面试追问。

目录里除 `SKILL.md` 外还有 `rubrics/`（5 个评分维度）、
`templates/`、`examples/`、`prompts/`、`docs/`，均为上游原样保留。
更新方式：从上游仓库重新覆盖拷贝（`tests/` 和 CI 配置已剔除）。

## 怎么用

两个 skill 都靠 description 自动触发，也可以直接点名：

```
/make-resume                          # 做一份可编辑简历
用 resume-jd-optimizer-cn 帮我针对这个 JD 优化简历
```

典型组合：先用 `resume-jd-optimizer-cn` 把内容和证据打磨好，
再用 `/make-resume` 出排版。

## 在自己机器上装同一套

```bash
# ASu-skills（用户级，全局可用）
claude plugin marketplace add Hisn00w/ASu-skills
claude plugin install asu-skills@asu

# resume-jd-optimizer-cn（用户级）
git clone https://github.com/coinluu/resume-jd-optimizer-cn.git \
  ~/.claude/skills/resume-jd-optimizer-cn
```

在本仓库里则无需任何操作——`.claude/settings.json` 和 `.claude/skills/` 已随 git 分发。
