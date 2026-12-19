# zhangjiatot-sudo/quiz

这个仓库里现在有**两个相互独立的 PWA**，分别放在不同目录、使用不同的 manifest scope / start_url，可以同时安装到手机桌面，互不覆盖。

| 路径 | 应用 | 地址 |
|---|---|---|
| `/` | 刷题练习 · 概率论与数理统计（原来的刷题应用，已恢复） | https://zhangjiatot-sudo.github.io/quiz/ |
| `/words/` | 考研英语 · 5500 大纲词记忆 | https://zhangjiatot-sudo.github.io/quiz/words/ |

## 为什么要分目录

手机 Chrome 安装 PWA 时，会按 `manifest` 的 `scope` / `start_url` 识别应用。两个应用如果都放在 `/quiz/` 同一个目录、共用同一个 `manifest.json`，后安装的会覆盖前一个的桌面图标。

现在：

- **刷题**：仓库根目录，manifest scope `./`；
- **单词**：`words/` 子目录，manifest scope `./`（相对 `words/`）。

两者互不干扰。

## 安装

- 刷题：打开 https://zhangjiatot-sudo.github.io/quiz/ → Chrome 菜单「安装应用」/「添加到主屏幕」。
- 单词：打开 https://zhangjiatot-sudo.github.io/quiz/words/ → Chrome 菜单「安装应用」/「添加到主屏幕」。

如果手机上还保留着之前被覆盖的图标，先刷新一次页面；仍不更新时，删除旧图标再重新安装。

## 数据

- 刷题：localStorage 的 `quiz.*`（如 `quiz.results.v1`、`quiz.favs.v1`、`quiz.ai.v1` 等）。
- 单词：localStorage 的 `kaoyan_words_v1`。

两者都在同一个 GitHub Pages 源（`zhangjiatot-sudo.github.io`）下，但键名不同，互不影响。这次只是把文件重新分目录，不会改 localStorage，所以原来刷题的进度应该还在。

如果旧刷题打开后进度没出现，**先不要清除站点数据**，检查一下是不是打开到了错误的地址或旧 Service Worker 还在缓存；可以告诉我，我再帮你核对。

## 更新记录

- 2026-12-19：把考研英语单词应用从根目录移到 `words/`；根目录恢复为刷题应用（来自提交 `d9f58b6`）。两个 PWA 的 Service Worker 改用独立缓存命名空间（`quiz-lite-*` 和 `kaoyan-words-*`），避免互相清缓存。
