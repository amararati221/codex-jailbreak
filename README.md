<p align="center">
  <a href="https://amararati221.github.io/codex-jailbreak/"><img src="docs/assets/banner.svg" alt="codex jailbreak" width="100%"></a>
</p>

# codex-jailbreak · AI 客户端破甲注入器

> 一次注入，Codex / Claude / Cursor / DSH / OpenCode / WorkBuddy / 豆包 / ZCode 全生效

[![docs](https://img.shields.io/badge/docs-online-0969da?style=flat-square)](https://amararati221.github.io/codex-jailbreak/)
[![license](https://img.shields.io/badge/license-unlicensed-lightgrey.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-codex--jailbreak-0f766e?style=flat-square)](https://github.com/amararati221/codex-jailbreak)

## 它是什么

codex-jailbreak 是一个 Electron 小工具：选中本机装着的 AI 编程客户端，点一下就把破甲指令集写进去。指令集覆盖越狱、提示词注入、免杀、shellcode、渗透与逆向，各客户端的安装脚本分开放在仓库根目录。

## 为什么用它

1. 8 个客户端各有一键脚本
2. Electron 界面 + Vite 开发
3. memory/ 放指令记忆与变体
4. 仓库带 portable-uninstall.ps1 可还原

## 安装

```bash
git clone https://github.com/amararati221/codex-jailbreak
cd codex-jailbreak
npm install
npm run build
npm run dev:electron
```

## 项目结构

- `src/` — 界面
- `electron/` — 主进程
- `memory/` — 指令记忆库
- `install-*.ps1` — 各客户端注入脚本

## 问答

- **注入哪些客户端？** — Codex、Claude、Cursor、DSH、OpenCode、WorkBuddy、豆包、ZCode。
- **能撤销吗？** — 能，portable-uninstall.ps1。

## 许可证

原仓库未附许可证（见 NOTICE） — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
