# AI 导演 Skill V2.3

把一句创作意图、已有脚本或分镜草稿转成可执行的逐镜导演稿。仓库提供 [director-skill-v2-3](director-skill-v2-3/) 一个安装目录，调用名为 `$director-skill-v2-3`。

## 从脚本到分镜

有脚本时，先通读全文，结合结尾、台词和动作说明脚本的核心意思，以及观众应该在哪一刻看懂什么。只有一句创作意图时，从结尾需要呈现的画面反推开场，并区分已知事实与导演提案。

详细分镜按[每镜二十项](director-skill-v2-3/references/blocking-camera.md#每镜二十项)展开。景别变化、机位与拍摄角度、焦段与景深、运镜路径与动机、人物调度和表演分别说明。第 18 项用分秒时间轴对齐动作、摄影、焦点和声音。交付前逐镜复查切点与连续性。

## 安装

将完整的 [director-skill-v2-3](director-skill-v2-3/) 文件夹复制到 `~/.codex/skills/`，保留 `SKILL.md`、`agents/` 和 `references/` 的相对位置。安装后入口文件应位于 `~/.codex/skills/director-skill-v2-3/SKILL.md`。

## 使用示例

**已有脚本**

> 使用 $director-skill-v2-3 导演下面的脚本。保留原台词和事件顺序，先说明核心意思，再给出逐镜导演稿，写清观众在哪一刻看见关键证据。

**只有一句创作意图**

> 使用 $director-skill-v2-3，把“她终于敢在一桌人面前说出自己的选择”拍成一段 30 秒的无对白短片。

## 参考资料

- [导演工作流](director-skill-v2-3/SKILL.md)
- [脚本理解和表达设计](director-skill-v2-3/references/expression-design.md)
- [逐镜连续性检查](director-skill-v2-3/references/continuity-qc.md)
- [来源与改编说明](director-skill-v2-3/references/provenance.md)和[上游许可证](director-skill-v2-3/references/upstream-licenses.md)
