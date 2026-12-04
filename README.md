# L00PLeGeNd · loopisme

做给 **coding agent** 用的本地证据与工具面压缩 —— 不是又一个聊天机器人框架。

| | |
| --- | --- |
| GitHub | [github.com/L00PLeGeNd](https://github.com/L00PLeGeNd) |
| Gitee（国内） | [gitee.com/loopisme](https://gitee.com/loopisme) |
| 搜索名 | **witnis-dev**（不是 witnis.se） |

---

## 现在主推

### [Witnis](https://github.com/L00PLeGeNd/Witnis) · [Gitee](https://gitee.com/loopisme/witnis)

给 Agent 的 **blast radius**：索引仓库、看改动波及谁、同一套证据挂到 PR。默认 verify 不开，直到你授权。

```bash
uvx witnis demo
```

不用 clone，一条命令出 look / impact 卡片。中文说明：[README.zh-CN.md](https://github.com/L00PLeGeNd/Witnis/blob/master/README.zh-CN.md)

### 配套 / 侧线

| 项目 | 一句话 | 入口 |
| --- | --- | --- |
| [Harnis](https://github.com/L00PLeGeNd/Harnis) · [Gitee](https://gitee.com/loopisme/harnis) | stdio seatbelt：在 MCP `tools/call` 进服务器前按策略拦一把 | 跟 Witnis 一起用，不当独立品牌 |
| [facadec](https://github.com/L00PLeGeNd/facadec) · [Gitee](https://gitee.com/loopisme/facadec) | 把臃肿 MCP 工具表编译成 `search` / `describe` / `call` 三件套 | [npm](https://www.npmjs.com/package/facadec) · [Playground](https://l00plegend.github.io/facadec/) |
| [码文 / code-for-word](https://github.com/L00PLeGeNd/code-for-word) · [Gitee](https://gitee.com/loopisme/code-for-word) | 高亮代码贴进 Word，格式不乱（毕设向，轻维护） | [网页版](https://l00plegend.github.io/code-for-word/) |

---

## 国内怎么装

优先 **PyPI / npm**；GitHub 慢时用 Gitee 读文档。

```bash
# Witnis（主推）
uvx witnis demo
# 或
pip install witnis

# facadec
npm i -g facadec
```

码文 Windows 包：Gitee Releases → `CodeForWord-Setup-*.exe`。

---

## 联系

- 技术讨论：各仓库 GitHub Issues / Discussions 优先  
- 国内：对应 Gitee 仓库 Issue 也可  

MIT / Apache-2.0 · 个人项目，主线在 Witnis。
