<p align="center">
  <img src="docs/assets/project-management-cover.svg" alt="ZMQ Project Management — 让项目持续前进，让共识留得下来。" width="100%">
</p>

<h1 align="center">ZMQ Project Management</h1>

<p align="center">
  面向 AI 协作的自适应项目管理 Skill<br>
  <sub>Clarity across iterations. Continuity across sessions.</sub>
</p>

<p align="center">
  <a href="https://github.com/night-silence-z/zmq-project-management/releases/tag/v2.3.0"><img alt="稳定版 v2.3.0" src="https://img.shields.io/badge/stable-v2.3.0-285A54?style=flat-square"></a>
  <a href="https://github.com/night-silence-z/zmq-project-management/actions/workflows/validate.yml"><img alt="Validation" src="https://github.com/night-silence-z/zmq-project-management/actions/workflows/validate.yml/badge.svg?branch=master"></a>
  <a href="LICENSE"><img alt="License Apache 2.0" src="https://img.shields.io/badge/license-Apache%202.0-374151?style=flat-square"></a>
  <a href="https://agentskills.io"><img alt="Agent Skills format" src="https://img.shields.io/badge/format-Agent%20Skills-374151?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://github.com/night-silence-z/zmq-project-management/releases/download/v2.3.0/zmq-project-management-v2.3.0.zip">下载 v2.3.0 稳定版</a> ·
  <a href="#quick-start">安装与使用</a> ·
  <a href="#operating-modes">何时升级流程</a> ·
  <a href="#validation">验证与边界</a>
</p>

<a id="capabilities"></a>

## v2.3.0 支持换对话接续、版本精简与恢复

做了十版原型，第二版却还被另一个页面引用。哪些能清理？换个对话，怎么让 AI 记得这个例外？这个 Skill 帮你找出仍在使用的版本，把工作稿、关键决定和下一步带到新对话。

<a id="workflows"></a>

| 遇到的事 | v2.3.0 怎么处理 |
| :-- | :-- |
| 长对话里反复混用新旧规则 | 交还结果后提醒一次，附可复制的接续词。仅因回复慢或轮数多不会提醒。 |
| 想知道旧版本能省多少空间 | 按子项目和用途分组，核对引用、交付件、回滚版本和 Git 检查点。先报告候选和风险，等你指定执行范围。 |
| 先把一批旧稿迁出试用 | 先备份并校验，记录恢复路径。换对话时带上批次状态，试用正常也不会自动删除备份。 |
| 日常迭代，反馈有大有小 | 局部样式改动不写管理记录；业务规则变了，就在原需求里替换旧规则。AI 为试用暂定的做法，不记作用户已确认。 |
| 子项目 B 引用了 A 报告的一段结论 | 注明出处和 B 实际采用的部分，原文仍由 A 维护。这不等于其他子项目也得遵守；只有明确共用的定义才作为共享约定。 |
| 同事问“经营周报现在改哪份，上次发的是哪份？” | 在已有入口用“经营周报”这样的业务名，分别指向当前工作稿、上次正式交付及其依据。不为导航搬文件、复制正文。 |
| 输入修正后，几份成果可能受影响 | 沿实际依赖检查受影响的计算或结论，保留项目必需检查。仍适用的证据可以复用；需要用户试用时，说清操作和预期。 |

它不是新的任务管理平台。已有文档、Issue、目录和版本控制都可以继续用；独立小任务不需要先建项目档案。

<a id="quick-start"></a>

## 安装与使用

1. [下载 v2.3.0 技能包（ZIP）](https://github.com/night-silence-z/zmq-project-management/releases/download/v2.3.0/zmq-project-management-v2.3.0.zip)。
2. 解压，把 **`zmq-project-management/` 整个目录**放入所用 AI Agent 的技能目录，保留目录名。升级时先备份再替换旧技能目录，不需要迁移业务项目或改写历史成果。
3. 在项目对话中点名技能，交代实际要做的事：

   ```text
   使用 $zmq-project-management。继续改订单 Demo：
   取消的订单不再计入成交额。请更新当前需求，并告诉我怎么试这条规则。
   ```

也可以直接克隆稳定版标签，只安装仓库中的 `zmq-project-management/` 目录。

```bash
git clone --branch v2.3.0 --depth 1 https://github.com/night-silence-z/zmq-project-management.git
```

[v2.3.0 发布说明](https://github.com/night-silence-z/zmq-project-management/releases/tag/v2.3.0) · [完整变更记录](CHANGELOG.md)

<a id="operating-modes"></a>

## 何时升级流程

| 模式 | 触发条件 | 留下什么 |
| :-- | :-- | :-- |
| **轻量日常迭代（默认）** | 在原方向内探索、实现、纠错、试用或接续 | 只更新确实变了的需求、状态或成果入口。方向不清时先问影响下一步的问题，不以建档为前提。 |
| **项目基线变化** | 改变已确认的目标、边界、关键定义、承诺或验收依据 | 在维护该约定的原文里记下新决定、理由和影响范围。 |
| **里程碑收口** | 明确要求正式定稿、冻结、发布、阶段验收或移交 | 核对本次交付物、版本、有效证据和未决事项。 |

风险决定要查多深，不决定是否收口。“今天先到这”只需留个恢复点；迭代次数多，也不等于要冻结版本。

<a id="validation"></a>

## 验证与边界

**已实现、AI 已检查、用户已验收，是三个不同的状态。** 技能管理项目连续性，不替代设计、开发、分析或业务验收，也不扩大工具权限或对外发送范围。

仓库提供[自动化测试](tests/)、[行为评估场景与方法](evals/README.md)和 [CI 运行记录](https://github.com/night-silence-z/zmq-project-management/actions)。[历史试跑记录](evals/trial-2.1.0-rc.1.md)仅覆盖 2.1 预发布阶段的模拟场景，不能据此判断当前版本的真实项目验收结果或估算 token、工时节省比例。

<details>
<summary><strong>给维护者：目录与本地验证</strong></summary>

```text
zmq-project-management/      # 可独立安装的技能包
  SKILL.md                  # 核心判断与按需路由
  agents/openai.yaml        # UI 元数据
  references/               # 按待解决的问题选读
  assets/templates/         # 可选项目模板
  scripts/                  # 初始化、定向健康检查、术语检查
docs/assets/                # 仓库介绍页封面
evals/                      # 行为场景与评分工具
tests/                      # 标准库自动化测试
```

```bash
python -m unittest discover -s tests -v
python evals/build_fixtures.py
python evals/score_run.py --help
```

评估夹具默认写入隔离临时目录。机器检查通过后，仍需审阅代理的实际行为与产物。

</details>

---

<p align="center">
  <strong>项目可以持续演进，共识不必每次重来。</strong><br>
  <sub>Built for thoughtful AI collaboration · <a href="LICENSE">Apache License 2.0</a></sub>
</p>
