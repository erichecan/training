# 袋中球童

![Golf scorecard capture and a simple score summary](assets/readme/training-hero.svg)

> A golf scorecard PWA with a small API and database-backed storage.

袋中球童项目把 PWA 静态页面与 `/api` 服务放在同一个 Cloud Run 应用中。服务端通过 Neon 保存应用数据；记分卡 OCR 是唯一需要外部识别服务密钥的功能。

## Repository setup

1. Configure the Neon database and apply `schema.sql`.
2. Set server-side environment variables for the database and optional OCR integration.
3. Place the PWA files under `public/` and start the Node server.

Use the deployment files and current environment template as the source of truth for Cloud Run settings. Do not commit secrets.

## 工程方法

我做复杂系统坚持架构先行：先定边界与契约，再用类型检查、单元测试和 CI 持续验证规则；每一步都可检查，最后由人审阅实际结果。
