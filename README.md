# DSH 社区插件市场 · 每日镜像

[DeepSeek Harness](https://github.com/deepseek-ai)（DSH）插件市场的**索引镜像**，按官方
*plugin market index format 1* 发布，数据来自社区目录
[awesome-dsh-plugin.com](https://awesome-dsh-plugin.com)（CC0-1.0）。

- 索引地址：
  **https://kun-nnn.github.io/dsh-plugin-market-index/index.json**
- 每天 18:00 UTC（约北京时间 02:00）由 GitHub Actions 自动重建一次
- 版本口径：`0.2.1-rc.5` / `0.2.2-rc.1` / `0.2.2-rc.3` **任一可安装即收录**，所以只面向
  新版 DSH 的插件不会被整条过滤掉

## 在 DSH 里添加

1. 左侧栏 **插件** → **发现**
2. 点 **添加索引源**，粘贴：

   ```
   https://kun-nnn.github.io/dsh-plugin-market-index/index.json
   ```

3. 之后即可在市场里搜索、按分类浏览、点安装

## 为什么有这个镜像

社区里另一个镜像（`aaamechanic/dsh-plugin-market`）自 2026-10-31 之后没有再重建，
且构建口径把「只声明 `0.2.2` 的新插件」整条过滤掉了。本仓库保持同一份数据、同一套
校验器，只是**每天自动重建**并使用多版本并集口径。

- 生成脚本：`build.mjs`（与上游镜像同源，含多版本过滤修复）
- 校验：写盘前用官方 `@deepseek-ai/dsh-plugin-market-index` 的 `parseMarketIndex` 校验
- 自动刷新：`.github/workflows/refresh.yml`

## 说明

- 本仓库只做目录镜像，**不修改**任何插件内容；收录以 awesome-dsh-plugin 为准
- 插件是否真实安装由 DSH 在安装时按 `engines.dsh` 再判断一次
- 第三方插件请自行判断可信度

## 许可

- 索引数据来自 [awesome-dsh-plugin](https://awesome-dsh-plugin.com)，CC0-1.0
- 构建脚本沿用上游镜像实现
