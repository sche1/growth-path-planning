# 成长路径规划 · growth-path-planning

把"我想学很多东西 / 想成为什么 / 想到达什么方向"的模糊一坨——**尤其是同时背着几条看起来分散的线**（DJ + 炒股 + 玩具 + 数学很正常）——变成一张**揭示跨线共底层、有先后依赖、有高杠杆优先级**的攻坚地图。一个 Claude Code skill。

> 核心卖点：人是复杂的，表面分散的多条线在底层往往共享同一批原子（特别是心法）。本 skill 把这些线拼成一张共底层 DAG，让那些"被多条线同时依赖的底层节点"自然浮成最高 ROI 攻坚点——**投一次，多条线一起前进**。

> **English TL;DR** — A Claude Code skill that turns a vague "I want to learn/become X" brain-dump into atomic hard-skills + mindset units, builds a dependency graph, and outputs a topologically-ordered, high-leverage-first roadmap. Optional independent red-team review. It only produces the plan — it does not execute learning or track progress.

## 它解决什么

想学的东西太多、方向太杂、不知道从哪下手——这个 skill 帮你：

1. 收下你任意形态的输入（一段话 / 草稿 / 旧文档），就关键缺口追问几句；
2. 拆成**硬技能**与**心法/内功**双轨的最小可学单元，标重要性与前置依赖；
3. 生成无环 **mermaid 依赖关系图**；
4. 标出**高杠杆地基项**（学会它能一次解锁一大片）；
5. 按依赖与高杠杆排出**分阶段攻坚顺序**；
6. 给"今天就能起手 / 够不着先放着"的洞察；
7. 可选：另派一个独立 AI **专门挑刺复核**这份规划。

## 安装

**方式一 · 手动复制（最稳，推荐）**
把 `skills/growth-path-planning/` 整个目录复制到你的 `~/.claude/skills/` 下即可：

```bash
cp -R skills/growth-path-planning ~/.claude/skills/
```

**方式二 · 作为 Claude Code 插件市场源**
本仓库根目录是一个标准 Claude Code 插件（`.claude-plugin/plugin.json` + `skills/`）。把本仓库作为 marketplace 源添加后安装插件 `growth-path-planning`（具体命令以你的 Claude Code 版本 `claude plugin --help` 为准）。

## 用法

安装后，在需要时说："帮我把想学的东西规划成路线"或直接触发 `/growth-path-planning`，按提示给出你想学的东西和想到达的方向即可。

## 一个虚构样例（节选）

输入："我想从后端转独立游戏，想学 Unity、游戏设计、像素美术、讲故事、发行……每周 10 小时。"

输出（节选）——高杠杆地基项按出度排序：

> 1. **Unity 脚本/组件模型**：整个 Unity 实操层总闸，解锁渲染/输入/状态/音频四条线。
> 2. **玩法第一性思维**：心法总源头，决定"做什么游戏"，零门槛今天就能练。

完整样例见 `skills/growth-path-planning/examples/`。

## 隐私

本 skill 是"方法"，不是任何人的数据。仓库内示例人物（林默）纯属虚构。你运行它产出的个人规划属你私有，不随本 skill 分发。

## 许可证

本项目以 [MIT](LICENSE) 许可证开源。
