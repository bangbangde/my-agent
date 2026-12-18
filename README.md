# my-agent

纯前端 BYOK Agent。当前只有工程骨架，不包含聊天、供应商请求、工具执行或会话存储。

## 本地开发

使用 Node.js 24 和 pnpm 11.24.0。在 VS Code 中打开本目录，可按提示安装推荐扩展。

```sh
pnpm install --frozen-lockfile
pnpm dev
```

开发和预览固定使用 http://127.0.0.1:4174/（不能同时运行）。端口占用时直接报错。

- `pnpm check`：Oxlint（含 React Hooks）、Prettier 格式、TypeScript 类型检查，只读。
- `pnpm lint`：只跑 Oxlint。
- `pnpm fix`：应用 Oxlint 安全修复，再运行 Prettier。
- `pnpm build`：类型检查并构建静态产物到 `dist/`。
- `pnpm preview`：在本机预览构建产物。

风格：两空格、LF、双引号、分号、尾逗号，JS/TS 默认 80 列。
