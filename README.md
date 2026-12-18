# jiangrun0213

这里记录我用 Strata 在不同显卡上部署 Qwen 的过程，包括量化选择、显存占用和推理速度。也收录了一些 Web 项目和常用工具。

## 按显卡查找实测

| 硬件 | 实测记录 | 主要内容 |
| --- | --- | --- |
| RTX 4090 Laptop · 16 GB | [Qwen4-35B-A3B 单卡部署](https://github.com/jiangrun0213/qwen4-strata-local) | 比较三种量化方案，配置 256K 上下文和视觉输入 |
| Tesla V100 · 16 GB | [单卡运行 DFlash2](https://github.com/jiangrun0213/strata-v100-notes/blob/main/dflash2-sm70/README.md) | 在 Volta 架构上启用投机解码，比较不同任务的加速效果 |
| 4 × RTX 3080 · 每卡 10 GB | [MTP 与 DFlash2 对比](https://github.com/jiangrun0213/strata-v100-notes/blob/main/qwen4-4x3080/README.md) | 比较不同量化精度下的吞吐量，分析显存对速度的影响 |
| 2 × Tesla V100 · 每卡 16 GB | [Flash-Next 125B 双卡部署](https://github.com/jiangrun0213/strata-v100-notes) | 从编译 Strata 到双卡加载，记录长上下文下的性能 |

**同一模型，换一组显卡，加速方案也会变。** 在这组 Qwen4-35B-A3B 测试中，单张 V100 用 DFlash2 更快，四张 RTX 3080 则用 MTP 更快。各篇记录都列出了测试配置，方便对照自己的机器。

### 工具调用排查

[为什么 Agent 会反复执行同一步？](https://github.com/jiangrun0213/strata-v100-notes/blob/main/agent-loop/README.md) 从一次客户端连续重发 89 轮的案例入手，区分输出截断、模型提前停止和客户端重复请求。

## Web 项目

- [saas-pingce](https://github.com/jiangrun0213/saas-pingce) · 多语言 SaaS 工具评测站，按类别浏览工具和对比文章。
- [sql-query-builder](https://github.com/jiangrun0213/sql-query-builder) · 可视化 SQL 查询构建器，支持选择字段、组合筛选条件、分组和排序。

## 收藏的开源项目（Fork）

- [clawpanel](https://github.com/jiangrun0213/clawpanel) · OpenClaw 管理面板。
- [build-openwrt](https://github.com/jiangrun0213/build-openwrt) · 通过 GitHub Actions 编译 OpenWrt 固件。
- [MoonTV](https://github.com/jiangrun0213/MoonTV) · 跨平台影视聚合播放器。

[浏览全部公开仓库](https://github.com/jiangrun0213?tab=repositories)
