# pi-volcengine-agent-plan

[English](./README.md) · 简体中文

火山方舟（Volcengine Ark）**Agent Plan** 订阅套餐的 [Pi](https://pi.dev) 自定义 provider 扩展。

开发与验证基线为 Pi 1.8.0；宿主 Pi 版本由 `peerDependencies` 声明。

## 这是什么

注册一个 `volcengine-agent-plan` provider，直连火山方舟 Agent Plan 专属 endpoint（`https://ark.cn-beijing.volces.com/api/plan/v3`），通过 OpenAI 兼容的 Chat Completions 协议调用套餐内的模型。只处理 Agent Plan，不处理 Coding Plan、普通按量 API 或其他火山引擎产品。

## 给谁用

已订阅火山方舟 Agent Plan 个人版、并希望在 Pi 中直接使用套餐内编码模型的开发者。

## 怎么运行

```bash
pi install npm:pi-volcengine-agent-plan
# 或进入本仓库根目录做本地开发
pi -e .
```

配置 API Key（任选其一）：

```bash
export ARK_API_KEY=你的火山方舟 API Key
# 或在 Pi 内 /login 后选择 volcengine-agent-plan
```

随后用 `/model` 选择 `volcengine-agent-plan` 下的模型，或：

```bash
pi --model volcengine-agent-plan/glm-5.2
```

## 开发、测试与公开契约入口

- 开发与贡献规则：[`AGENTS.md`](./AGENTS.md) 与 [`doc/README.md`](./doc/README.md)。
- 测试：[`test/README.md`](./test/README.md) 与 [`test/provider.test.ts`](./test/provider.test.ts)；覆盖 provider 注册、模型配置与兼容性行为。
- 公开契约：现行边界与模型目录见 [`doc/规格/火山方舟-Agent-Plan-接口事实.md`](./doc/规格/火山方舟-Agent-Plan-接口事实.md)（中文），实现见 [`index.ts`](./index.ts)。外部来源链接、核实日期与本机探测记录在 [`doc/references/`](./doc/references/)，不是现行权威。

## 目录与入口

- `index.ts` — 扩展入口，注册 provider、认证与模型目录。
- `doc/` — 文档入口与分层说明：`doc/README.md` 为地图，`doc/规格/` 为现行事实，`doc/决策档案/` 为决策档案，`doc/references/` 为来源与验证证据。
- `test/` — provider 注册、模型配置与兼容性行为测试。

## 验证

```bash
npm run check   # 类型检查
npm test        # 行为测试
pi --list-models | grep volcengine-agent-plan
```
