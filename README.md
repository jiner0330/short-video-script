# 🎬 短视频口播脚本设计方法论

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Use with ChatGPT](https://img.shields.io/badge/use_with-ChatGPT-74aa9c)](prompt.md)
[![Use with Claude](https://img.shields.io/badge/use_with-Claude-d97757)](prompt.md)
[![OpenClaw Skill](https://img.shields.io/badge/OpenClaw-Skill-6366f1)](SKILL.md)

> 一套不靠焦虑、不靠恐吓、不靠标题党的短视频口播脚本设计方法论。基于真实数据表现验证的六种可复用模式。

---

## 这是什么

一个给内容创作者的脚本设计系统。核心发现来自一条在抖音跑出最好数据的脚本——拆解后提炼出 **六种模式 + 情绪曲线 + 逐段检查清单**。

**适合谁用：**
- 做口播类短视频，想提高内容深度
- 不想靠焦虑和恐吓赚流量
- 想建立系统化的脚本设计流程
- 做 AI/科技/商业/读书类内容

**不适合谁：**
- 追求"3秒爆款公式"的
- 想做纯娱乐/搞笑内容的
- 喜欢"炸裂""颠覆""惊艳"这类词的

---

## 核心概念

### 痛点 ≠ 焦虑

这套方法论最重要的区分：

- **痛点** = 已经发生的问题 → 可用。"用ChatGPT写汇报，领导说没灵魂"（真实经历）
- **焦虑** = 对未发生之事的过度担心 → 禁用。"你的岗位明年就不存在了"（恐慌叙事）

### 情绪曲线

```
好奇心 ──→ 认同感 ──→ 获得感        ← 我们的
震惊   ──→ 恐惧   ──→ 紧迫          ← 他们都在用的（不要学）
```

---

## 六种可复用模式

| 模式 | 核心结构 | 适用 |
|:---|:---|:---|
| 🎣 **数据反直觉钩子** | 权威来源 + 反直觉数据 + "意味着什么" | 有研究报告的选题 |
| 🔄 **身份反转** | 旧假设"只有A才能X" → "B也可以" | 挑战刻板印象 |
| ⚖️ **贬值/升值张力** | 旧能力贬值 + 新能力升值 + 指路 | 行业趋势变化 |
| 🛤️ **两条路线对比** | A选择 vs B选择 → 市场信号 → 可迁移结论 | 商业案例 |
| 📊 **数据分层递进** | 规模→身份→差距→趋势 | 任何数据段落 |
| 🎯 **具体场景收尾** | 不讲"你要记住"，讲"比如你遇到" | 方法论落地 |

---

## 快速开始

### 方式1：复制 Prompt 到任何 LLM

把 [`prompt.md`](prompt.md) 的内容复制到 ChatGPT、Claude、Kimi 的系统指令里。然后告诉它你的选题，它就会按方法论输出脚本。

适用于：ChatGPT / Claude / Gemini / Kimi / DeepSeek / 任何通用 LLM

### 方式2：OpenClaw Skill（自动加载）

```bash
# 安装到当前 workspace
openclaw skills install short-video-script

# 或全局安装
openclaw skills install short-video-script --global
```

安装后，agent 自动加载设计规范。只需说"帮我设计一条短视频脚本，选题是……"，agent 就会按方法论执行。

适用于：OpenClaw 用户

---

## 文件结构

```
short-video-script/
  README.md              ← 你正在看的
  prompt.md              ← 通用 Prompt 模板（复制到任何 LLM）
  SKILL.md               ← OpenClaw Skill 格式
  references/
    examples.md          ← 脚本案例
```

---

## 方法论来源

这套系统提炼自 [J-Jiner](https://github.com/jiner) 的视频号运营实践。一条关于"Anthropic编程研究报告"的脚本在抖音跑出了账号历史最好数据——拆解后发现了六种可复用的模式。

---

## License

MIT — 随便用，注明出处就行。
