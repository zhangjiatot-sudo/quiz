# zhangjiatot-sudo/quiz

这个仓库（`/quiz/`）是**刷题练习 · 概率论与数理统计**。考研英语单词应用已经移到独立仓库：

| 应用 | 地址 |
|---|---|
| 刷题练习（本仓库） | https://zhangjiatot-sudo.github.io/quiz/ |
| 考研英语 · 5500 大纲词记忆（独立仓库 `kaoyan-words`） | https://zhangjiatot-sudo.github.io/kaoyan-words/ |

## 为什么要分开

手机 Chrome 安装 PWA 时，会按 `manifest` 的 `scope` / `start_url` 识别应用。之前单词应用放在 `/quiz/words/`，scope 嵌套在刷题的 `/quiz/` 里，Android Chrome 对嵌套 scope 支持不可靠，后安装的应用会把前一个桌面图标覆盖掉。

现在两个应用的路径和 scope 完全不嵌套：

- 刷题：`/quiz/`（本仓库，scope `./`）
- 单词：`/kaoyan-words/`（独立仓库，scope `./`）

## 安装

先卸载手机上之前测试安装的旧图标（**不要清除站点数据**），然后分别重新安装：

- 刷题：https://zhangjiatot-sudo.github.io/quiz/
- 单词：https://zhangjiatot-sudo.github.io/kaoyan-words/

Chrome 菜单 →「安装应用」/「添加到主屏幕」。

## 数据

- 刷题：localStorage 的 `quiz.*`
- 单词：localStorage 的 `kaoyan_words_v1`

两者都在 `zhangjiatot-sudo.github.io` 同一个源下，但键名不同；这次只是移动文件/仓库路径，不会清 localStorage，所以原来的进度应该还在。

## 说明

- 原来的 `/quiz/words/` 已移除，不要再从该地址安装单词应用。
- 刷题的 `manifest.json` 已加显式 `id: "./index.html"`，保证应用身份稳定。
