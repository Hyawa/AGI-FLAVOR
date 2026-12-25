# AGI FLAVOR

**AGI FLAVOR：面向通用家用仿人机器人的混合认知架构**

Lucas Richard dos Santos Silva — 2026 年 12 月

以 PDF 形式发布的架构与立场论文，供**同行评审**使用。

> **给审稿人的说明：** 本文是一篇理论性架构论文，不声称任何实证结果；文中提出可检验假设（H1–H4）、类型化 JSON 契约、验证计划以及可证伪标准。

## 供同行评审的预印本

[`preprint.pdf`](preprint.pdf)

本仓库仅发布 PDF；LaTeX 源文件保留在本地，不纳入版本控制，以方便共享与协作评审。

## 语言版本

- [English](README.md)（主版本）
- [Português](README.pt.md)
- [Español](README.es.md)
- [中文（简体）](README.zh.md)
- [Français](README.fr.md)

## 论文内容

- **架构（第 3 节）：** 对 $\mathcal{A} = (\mathcal{S}_2, \mathcal{S}_1, \mathcal{M}, \mathcal{J}, \Pi, \mathcal{K})$ 的形式化定义，将异步审议（0.5–1 Hz）与本地控制（30–50 Hz）分离。
- **JSON 契约（第 4 节）：** 审议与动作之间可校验、可审计的类型化接口，内嵌成功判据。
- **无需持续重训的学习（第 5 节）：** 多模态评判器将经验固化到情景记忆中，区分认知学习与运动学习。
- **可检验假设（第 3.2 节与第 7 节）：** H1（解耦）、H2（通过记忆摊薄成本）、H3（闭环改进）、H4（由本地安全内核保障安全）。
- **验证路线图（第 7 节）：** 阶段、基线、消融实验、指标与证伪标准。

---

**脚注 — 引用：** 欢迎在您自己的研究和论文中引用本工作，只需注明作者并引用本预印本即可。

在 LaTeX 中引用时，请将以下条目加入您的 `.bib` 文件：

```bibtex
@misc{silva2026agiflavor,
  author       = {Lucas Richard dos Santos Silva},
  title        = {AGI FLAVOR: A Hybrid Cognitive Architecture for General-Purpose Domestic Humanoid Robotics},
  year         = {2026},
  month        = {dec},
  howpublished = {Preprint, https://github.com/Hyawa/AGI-FLAVOR}
}
```

然后在正文中以 `\cite{silva2026agiflavor}` 引用。
