# DeepSeek Harness 官方插件索引

索引地址（格式 1，可直接添加到 DeepSeek Harness 的 **插件 → 发现 → 添加索引源**）：

https://isencher.github.io/dsh-official-plugin-index/index.json

## 内容

- 27 个官方公开、声明 `dsh.bundle` 的可独立安装组合包：18 个可选组合包、2 个按需组合包、7 个官方连接器。
- 共 632 个已发布版本，27 个包的最新版本均为 `0.4.0-rc.1`。
- 27 个图标都内联在索引中；声明的排序键为 `npm_weekly_downloads`，初始降序。
- 生成时未设置 `GITHUB_TOKEN`，所以没有 `github_stars`。
- 来源固定为 [deepseek-ai/deepseek-harness@a27af8b](https://github.com/deepseek-ai/deepseek-harness/tree/a27af8b2726eccfcbdbffc1c79b5100248bb81bc) 中 `packages/util/official-bundles/src/bundles.ts` 的 `OPTIONAL_BUNDLES`、`ON_DEMAND_BUNDLES` 和 `CONNECTOR_BUNDLES`，顺序与索引一致。
- 使用 [插件市场索引参考生成器](https://github.com/deepseek-ai/deepseek-harness/blob/master/apps/plugin-market-generator/README.zh.md) 生成，并通过 `@deepseek-ai/dsh-plugin-market-index@0.4.0-rc.1` 的 `parseMarketIndex` 校验。

## 文件

- `index.json`：可发布的插件索引，本次重新生成后全部图标仍内联，因此没有 `icons/` 目录。
- `plugins.txt`：生成器输入来源列表。

## 在 DSH 中使用

在 DSH 的插件页开启「自定义插件索引」实验性组合包，然后打开**发现**标签页，点击**添加索引源**并粘贴上面的索引地址。这是生成时的公开 npm 数据快照；DSH 会按当前版本选择兼容的插件版本。
