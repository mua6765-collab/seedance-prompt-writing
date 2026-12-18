# Seedance 2.5 提示词优化 / Seedance 2.5 Prompt Writer

按**火山引擎官方规范**编写、改写和优化 Doubao-Seedance-2.5 系列（Seedance-2.5 / Seedance-2.5-flash）视频生成提示词的 WorkBuddy 插件。

规范来源：
- 《Doubao-Seedance-2.5 系列提示词指南》：https://docs.volcengine.com/docs/ark/seedance-2-5-prompt-guide
- 《Doubao-Seedance-2.5 系列教程》：https://ark.volcengine.com/ark/region:cn-beijing/docs/seedance-2-5

## 能干什么

- **文生视频（T2V）**：把一句话需求扩写成导演思维的结构化提示词（概述 → 分段情节 → 贯穿细节）。
- **首帧 / 首尾帧生视频**：锚定首帧向前发展，或写清首帧到尾帧的连续路径。
- **全模态参考生视频（R2V）**：理清 @图片 / @视频 / @音频 素材的指代关系，多素材不打架。
- **视频编辑**：「保留什么、改什么」说清楚，自动带上编辑类关键词和正确参数（`ratio=adaptive`、`duration=-1`）。
- **视频延长**：向前/向后续写，自动带延长类关键词。
- **参数建议**：每条提示词附带 ratio / duration / omni_reference_task_type 建议值。
- **稳定性提示**：素材数量、时长超官方推荐区间时提前预警，少抽卡。

## 用法示例

装好插件后直接说：

- 「帮我写个 Seedance 提示词：一只熊猫从草坡上滚下来，纪录片风格」
- 「首尾帧生视频，首帧是小人在砖块下，尾帧是小人在走，帮我组织 prompt」
- 「优化这段即梦提示词，我要编辑视频把人物换成参考图里的造型」
- 「@视频1 往后延长 5 秒，帮我写延长提示词」

## 插件结构

```text
seedance-prompt-writing/
├── .codebuddy-plugin/plugin.json        插件清单（Agent Plugins 1.0.0 标准）
├── ai.workbuddy/assets/icon.svg         图标
├── skills/seedance-prompt-writing/
│   ├── SKILL.md                         技能入口：任务判断 + 写作流程 + 输出规则
│   └── references/
│       ├── task-types.md                任务类型、触发条件、参数约束、素材上限
│       └── prompt-guide.md              结构化提示词写法 + 四类任务完整示例
└── README.md
```

## 安装

这是 WorkBuddy 本地插件（workbuddy-plugins-local 市场）。把本仓库克隆到：

```text
~/.workbuddy/plugins/marketplaces/workbuddy-plugins-local/seedance-prompt-writing
```

然后在 WorkBuddy 插件市场的「本地」分类中启用即可。

## 说明

- 插件本身不调用任何外部 API，不需要授权，纯提示词工程知识包。
- 提示词规范以火山引擎官方文档为准；官方文档更新后欢迎提 PR 同步。
- 图标为生成的简洁 SVG，可自由替换（`ai.workbuddy/assets/icon.svg` 或 `icon.png`）。

## License

MIT
