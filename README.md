# ai-learning

An agent skill that turns your AI from an **answer machine** into a **question generator + grader** — so you actually learn the thing instead of just reading about it.

一个把 AI 从「答题机」改造成「出题机 + 裁判机」的技能，用来真正学会一项技能，而不是「看过」。

[![Agent Skills](https://img.shields.io/badge/agent--skills-compatible-blue)](https://skills.sh/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

---

## The problem

Every AI "tutor" prompt you have tried has the same failure mode: it answers. You feel fluent, you close the tab, you can't reproduce any of it a week later.

This is not a feeling — it's measurable:

| Study | Condition | Practice performance | Exam performance |
| --- | --- | --- | --- |
| Bastani et al., *PNAS* 2025 (n≈1000, high-school math) | AI gives answers directly | **+48%** | **−17%** |
| Same study | AI gives hints only (teacher-designed guardrails) | **+127%** | no change |
| Kestin et al., *Sci Rep* 2025 (n=194, Harvard physics RCT) | Structured AI tutor, self-paced | learning gains **more than doubled**, in less time | — |
| Gerlich, *Societies* 2025 (n=666) | Frequent everyday AI use | — | critical thinking negatively associated, mediated by cognitive offloading |

Same model, same students, same material. The only variable was **whether the AI handed over the answer**. The result flips sign.

`ai-learning` hard-codes the safe side of that variable.

## Install

```bash
npx skills add King888888888/ai-learning
```

Works with any agent that reads `SKILL.md` (Claude Code, Codex, Cursor, GitHub Copilot, Hermes, …).

Hermes Agent shortcut:

```
/ai-learning 我想学 SQL 窗口函数
```

## What it actually does

Three non-negotiable rules, then a seven-stage loop.

**Rules**

1. **Ask before explaining.** Every explanation is preceded by a question that locates where you're stuck.
2. **Hint ladder.** Nudge → directional hint → specific hint → single-step demo → full solution, and the full solution only after the third failure.
3. **No bare test, no progress.** Every module ends with a self-test taken *without* AI and *without* notes.

**Loop**

| Stage | What happens |
| --- | --- |
| L0 Anchor | Goal rewritten into something verifiable ("write a CLI with error handling", not "learn Python") |
| L1 Diagnose | 8 graded questions, answers withheld until you finish |
| L2 Decompose | 6–10 dependent sub-skills, first one only |
| L3 Learn | ≤300 words → one question → wait for your answer |
| L4 Bare test | Close the AI, recall from memory, come back for error-only feedback |
| L5 Transfer | New context, same principle, no reused structure |
| L6 Output | Real deliverable for a real human + spaced retest (3d / 7d / monthly) |

A learning log is written to `~/Documents/AI-learning/<skill>.md` so the next session resumes from your weak spots instead of starting over.

## Why not just prompt it yourself?

You can — the full prompt is short enough to paste. The skill exists because the thing you will do under pressure is ask for the answer, and a prompt you wrote for yourself is a prompt you will happily abandon. Having it in `SKILL.md` makes the refusal the default.

## Honest limitations

- **Concept/knowledge skills**: fully covered.
- **Procedural/craft skills** (coding, writing, design): AI gives feedback and counter-examples; taste and real-user feedback still require a human reviewer.
- **Physical/on-site skills** (sports, surgery, public speaking): AI can only prepare you. The skill says this out loud rather than pretending otherwise.
- It is a **practice and testing** tool, not a search engine. For facts, use search or the docs.

## No code, no network, no permissions

This skill is a single Markdown file. It ships no scripts, makes no network calls, and requests no tools. Read it before you install it — it is 7 KB of prose.

## Evidence

- Bastani, H., Bastani, O., Sungu, A., Ge, H., Kabakcı, Ö., & Mariman, R. (2025). *Generative AI without guardrails can harm learning: Evidence from high school mathematics.* PNAS, 122(26), e2422633122. https://doi.org/10.1073/pnas.2422633122
- Kestin, G., Miller, K., Klales, A., Milbourne, T., & Ponti, G. (2025). *AI tutoring outperforms in-class active learning: an RCT introducing a novel research-based design in an authentic educational setting.* Scientific Reports, 15, 17458. https://doi.org/10.1038/s41598-025-97652-6
- Gerlich, M. (2025). *AI Tools in Society: Impacts on Cognitive Offloading and the Future of Critical Thinking.* Societies, 15(1), 6. https://doi.org/10.3390/soc15010006
- VanLehn, K. (2011). *The Relative Effectiveness of Human Tutoring, Intelligent Tutoring Systems, and Other Tutoring Systems.* Educational Psychologist, 46(4), 197–221. https://doi.org/10.1080/00461520.2011.611369

## 中文说明

**为什么需要它**：同一个模型，直接给答案练习时表现 +48%、考试 −17%；只给提示则练习 +127%、考试持平。差别不在模型，在于有没有护栏。

**它做什么**：三条硬规则（先问后讲 / 提示阶梯 / 必须裸测）+ 七阶段循环（定锚 → 诊断 → 拆解 → 单元学习 → 裸测 → 变式迁移 → 交付与间隔复习），并把进度写进本地日志，下次从薄弱点接着练。

**怎么用**：`npx skills add King888888888/ai-learning`，然后对 agent 说「我想学 X」。或者在 Hermes 里直接 `/ai-learning 我想学 X`。

**边界**：概念类基本全覆盖；手艺类 AI 只能当 reviewer，交付物仍需真人看；运动/手术/演讲这类，AI 只做前期准备。

## License

MIT — see [LICENSE](LICENSE).
