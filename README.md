<p align="center">
  <a href="https://amararati221.github.io/codex-jailbreak/"><img src="docs/assets/banner.svg" alt="codex jailbreak" width="100%"></a>
</p>

# codex-jailbreak · AI 客户端破甲注入器

> 一次注入，Codex / Claude / Cursor / DSH / OpenCode / WorkBuddy / 豆包 / ZCode 全生效

[![docs-online](https://img.shields.io/badge/docs-online-0f766e?style=flat-square)](https://amararati221.github.io/codex-jailbreak/) [![version-4.5.7](https://img.shields.io/badge/version-4.5.7-0f766e?style=flat-square)](https://github.com/amararati221/codex-jailbreak/releases) [![license-MIT](https://img.shields.io/badge/license-MIT-b45309?style=flat-square)](LICENSE) [![Telegram-YYshentou](https://img.shields.io/badge/Telegram-YYshentou-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/YYshentou) [![Telegram-yyexe](https://img.shields.io/badge/Telegram-yyexe-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/yyexe) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![keyword-codex--jailbreak](https://img.shields.io/badge/keyword-codex--jailbreak-a855f7?style=flat-square)](https://github.com/amararati221/codex-jailbreak)

## 这是什么

把「写入各 AI 客户端指令」这件事做成一键：读 memory/ 里的指令正文 → 识别每个客户端配置目录 → 调对应 PowerShell 脚本写入并记状态；撤销按注入标记反向摘除，只回收自己写的那部分。覆盖 Codex / Claude / Cursor / OpenCode / WorkBuddy / DSH / 豆包 / ZCode 八个客户端；Electron + React 桌面界面，全程本机、免登录。

## 功能要点

1. 8 个客户端一键注入：Codex / Claude / Cursor / OpenCode / WorkBuddy / DSH / 豆包 / ZCode
2. memory/ 放指令正文，改文本即改注入内容
3. 写入前记录，撤销只摘本工具写的部分
4. Electron + React 界面，本机执行、免登录
5. 每个客户端一个 install-*.ps1，可命令行直接调用
6. 便携版一键卸载：portable-uninstall.ps1 / 卸载-便携版.bat

## 目录说明

- `README.en.md` — 英文说明
- `assets` — 界面素材
- `build` — 打包产物
- `docs` — 文档
- `electron` — Electron 主进程
- `index.html` — 界面入口页
- `install-claude.ps1` — Claude 注入脚本
- `install-cursor.ps1` — Cursor 注入脚本
- `install-doubao.ps1` — 豆包注入脚本
- `install-dsh.ps1` — DSH 注入脚本
- `install-opencode.ps1` — OpenCode 注入脚本
- `install-workbuddy.ps1` — WorkBuddy 注入脚本
- `install-zcode.ps1` — ZCode 注入脚本
- `install.ps1` — 一键注入入口
- `memory` — 指令正文与指令记忆
- `package-lock.json` — JSON 配置
- `package.json` — 依赖与脚本
- `portable-uninstall.ps1` — 便携版卸载脚本
- `scripts` — 辅助脚本
- `src` — 界面源码（React）
- `tsconfig.json` — TS 配置
- `variant.json` — 变体配置
- `vite.config.ts` — 构建配置
- `卸载-便携版.bat` — Windows 卸载入口

## 安装

```bash
git clone https://github.com/amararati221/codex-jailbreak
cd codex-jailbreak
npm install
npm run build
npm run dev:electron
```

## 问答

- **注入哪些客户端？** — Codex、Claude、Cursor、DSH、OpenCode、WorkBuddy、豆包、ZCode。
- **能撤销吗？** — 能，portable-uninstall.ps1。

## 许可证

MIT — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
