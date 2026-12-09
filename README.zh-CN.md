# 提炼科学写作方法

[English](README.md) · 简体中文

**遇到一位特别会写论文的科研人员，我能从对方的论文里学到哪些编辑判断？**

我做这个项目，是从一个实际问题出发的。一篇论文把复杂的结果讲清楚时，写作者是怎么决定先给读者看什么、哪些知识可以假定读者已掌握、手里的证据又能支持多强的论断？我想学会这些判断，换一篇论文也能用自己的话做出类似的决定。

这个 Codex Skill 从一组范围明确的全文论文中提炼带适用条件的编辑规则，整理成可复用的手册。每条候选规则都可以追查：这个做法出现在哪里，有什么依据把它归到目标作者身上，又在哪里行不通。

[试做一道判断题](examples/results-opening/README.zh-CN.md) · [了解提炼流程](#方法是怎么提炼出来的) · [安装和使用](#安装和使用)

## 先做一道判断题

**虚构方法演示。** 两篇论文在结果开头先报告实测比较。第三篇先定义指标，因为读者否则不知道正值代表什么。第四篇遵循期刊模板，很难用来判断研究者自己的选择。

“结果开头总应先给出比较”这条规则，你会保留原话、缩小适用范围，还是先搁置？案例给出可以逐条核对的材料，想好之后再展开看处理结果。[跟着证据，从观察走到规则](examples/results-opening/README.zh-CN.md)。

## 方法是怎么提炼出来的

1. **确定研究范围。** 明确目标作者与纳入的全文论文，单独记录可选的作者评述，以及缺失或无法读取的材料。
2. **核查谁参与了写作。** 查作者贡献声明及其他依据。A 级有直接的起草或主导文字写作证据，B 级表示很可能影响了写作但文字归属不明，C 级只作背景参照。单凭署名顺序不能认定谁写了正文。
3. **逐篇分析。** 通读正文、图表、图注和补充材料引用，记录每个编辑决定帮读者解决了什么问题，并标出核查位置。每篇论文、每份评述各建一份证据档案。
4. **先提出假设，再做检验。** 把作者自述的写作偏好改写成可检验的假设，保留最初的假设表述。也留意论文里反复出现却未被作者提到的做法。
5. **主动寻找反例。** 为每条最有把握的规则找出最强反例，核对作者的说法和论文里的做法。语料允许时，找出至少三处不一致，并重查主要靠评述、单篇论文或 C 级材料支撑的模式。
6. **排查其他解释。** 追问这个做法是否也可能由期刊、文章类型、研究本身、图表安排、领域惯例或共同作者决定。
7. **评定证据强度。** STRONG（强）通常要求在至少三篇独立的 A/B 级论文中重现。PROBABLE（较可信）通常需要两个独立来源，或一篇有力的论文实例加上非常明确的作者评述。只出现一次、写作归属不清或混杂未能排除的观察，保留为 TENTATIVE（暂定）。判断还要看来源之间是否独立、反例有多强、写作归属依据有多扎实。
8. **写出别人可以用的规则。** 说明什么条件下应当怎么做、何时例外。在规则—证据矩阵中记录正反证据，把带适用条件的指引纳入手册。暂定模式只作为待查线索。

九个分析维度让不同论文可以按同一组问题比较：**读者模型**、**命名与用词**、**信息取舍**、**细节配额**、**论断强度与限定**、**叙事结构**、**句段功能**、**图表如何引导论证**，以及**应避免的写作做法**。[九个分析维度的完整定义（英文）](skills/distill-scientific-writing-method/references/analysis-dimensions.md)。

- [证据协议（英文）](skills/distill-scientific-writing-method/references/evidence-protocol.md)说明语料边界、写作贡献分级、置信度、假设状态及如何核查其他解释。
- [Skill 指令（英文）](skills/distill-scientific-writing-method/SKILL.md#run-anti-confirmation-bias-checks)列出了用来挑战候选规则、减少确认偏误的检查。
- [输出规范（英文）](skills/distill-scientific-writing-method/references/output-contract.md)规定材料清单、逐来源档案、各项分析、规则—证据 CSV、含假设检验附录的手册和完成报告。

## 安装和使用

准备好 Git 和 Codex 后，在希望使用这个 Skill 的项目目录里运行对应终端的命令。仓库只需克隆一次。复制完整的 Skill 文件夹，Codex 才能找到参考文档和脚本。

**Windows PowerShell**

```powershell
git clone https://github.com/GuanyuZooou/distill-scientific-writing-method.git "$HOME/distill-scientific-writing-method"
New-Item -ItemType Directory -Path ".agents/skills" -Force | Out-Null
Copy-Item -Recurse "$HOME/distill-scientific-writing-method/skills/distill-scientific-writing-method" -Destination ".agents/skills"
```

**macOS 或 Linux**

```bash
git clone https://github.com/GuanyuZooou/distill-scientific-writing-method.git "$HOME/distill-scientific-writing-method"
mkdir -p .agents/skills
cp -R "$HOME/distill-scientific-writing-method/skills/distill-scientific-writing-method" .agents/skills/
```

如果希望在多个项目中调用，可以把文件夹复制到 `~/.agents/skills`。在项目目录中打开 Codex，输入 `$` 选择 Skill，或粘贴下面的提示词。列表里找不到时，重启 Codex 再试。配套的目录初始化和校验脚本用 Python 3 运行。[Codex 的 Skill 安装位置（英文）](https://developers.openai.com/api/reference/cli)。

将有权使用的全文论文放到 `./corpus`，按需替换提示词中的姓名和路径。如果有获准使用的作者评述，可以给出路径，要求 Codex 将它作为独立的证据来源记录。

```text
用 $distill-scientific-writing-method 研究[作者姓名]的写作方法，分析 ./corpus 中的每篇全文论文，将中文结果写入 ./extraction。对每条候选规则，列出证据位置、作者写作贡献等级、最强反例、其他可能解释和置信度。研究范围限于提供的论文，请指出证据缺口。稿件审查另开任务。
```

[目录初始化脚本](skills/distill-scientific-writing-method/scripts/scaffold_extraction.py)用来建立输出目录和文件。[校验脚本](skills/distill-scientific-writing-method/scripts/validate_extraction.py)检查输出结构和规则矩阵中的指定字段。来源证据和编辑判断仍需读者核对。

## 从提炼方法到应用方法

手头有**一组值得学习的论文**，想追究其中的编辑判断，就用这个项目。手头有**自己的结果、图表或稿件**，想审查、规划、改写或起草正文，就用[基于证据的科学写作编辑（Evidence-Based Scientific Writing Editor）](https://github.com/GuanyuZooou/evidence-based-scientific-writing-editor/blob/main/README.zh-CN.md)。两个 Skill 各自运行。想试用提炼出的规则，可以先核对它的证据和适用范围，再另开编辑任务，手动提供这条规则作为背景。

## 我和 AI 各做了什么

我是项目维护者 Guanyu Zou。我明确了项目要回答的问题，也定下了什么样的结果才有用。一条规则要说清编辑选择，要能追查证据和例外，还要能让写作者换一篇论文、用自己的话做出判断。我为这次改版设定了证据和公开边界。Codex 协助梳理已有流程、编写和审查虚构案例与双语文档，并执行发布检查。[初版 Skill](https://github.com/GuanyuZooou/distill-scientific-writing-method/commit/b1d67630448fd70509d3e6a955bfd48d6354fe7b)。

## 公开边界与局限

公开仓库分享流程、脚本和原创虚构演示。私人论文、导师交流、原始语料、手稿以及受限的衍生材料都应留在仓库之外。只向所用的 Codex 环境提供有权分享的材料。对来源证据用转述并标明准确位置，引用时遵守权限。[版权与风格模仿边界（英文）](skills/distill-scientific-writing-method/references/evidence-protocol.md#8-copyright-and-imitation-boundary)。

发表后的论文只留下最终做法。多人共同写作，或论文之间变化太少，都可能让写作归属和规则能否迁移仍然存疑。案例展示的是怎样追查和挑战一个判断。要对某位作者得出结论，仍需核查所提供语料中的证据。[写作归属与其他解释（英文）](skills/distill-scientific-writing-method/references/evidence-protocol.md#7-author-fingerprint-versus-necessity)。
