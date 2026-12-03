# 开源方案调研与取舍

查询快照：2026-12-03。Stars 取仓库总量；日期为 GitHub `pushed_at` 的 UTC 日期，不等于默认分支 HEAD 提交日期。规模和活跃度是筛选信号，不抵消未授权、适配失败或不可维护等问题。

| GitHub 仓库 | Stars | 最近推送 UTC | 许可证状态 | 决策 |
|---|---:|---|---|---|
| [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) | 156,412 | 2026-12-01 | Apache-2.0 | 参考 Android 键鼠事件与连接生命周期；不默认引入镜像窗口或运行时依赖，不推定雷电兼容。 |
| [microsoft/PowerToys](https://github.com/microsoft/PowerToys) | 141,727 | 2026-12-03 | MIT | 参考 FancyZones 的分区、预览与定位交互；不引入整个套件。 |
| [duckmartians/Mouse-Synchronization](https://github.com/duckmartians/Mouse-Synchronization) | 9 | 2026-10-06 | 未确认 | 对比网格、快捷键和鼠标同步交互；未确认可复用源码与授权，只观察行为。 |
| [ok-oldking/MirrorInput](https://github.com/ok-oldking/MirrorInput) | 1 | 2026-06-05 | 未确认 | 与 Windows 多目标输入高度相关，作为行为对照；不复制代码。 |
| [invidtiv/LDControl](https://github.com/invidtiv/LDControl) | 0 | 2026-10-18 | 未确认 | 参考实例管理交互；描述面向 LDPlayer 9，不推定支持本项目目标版本，不复制代码。 |

数据入口：GitHub REST `GET /repos/{owner}/{repo}` 中的 `stargazers_count`、`pushed_at` 和 `license.spdx_id`。`license` 为空不证明无许可证，但在独立确认授权之前不能复制、移植或分发。小型候选属于公开对照，不声称均为可复用开源项目。

## 采用方式

1. **布局**：以 [FancyZones 官方文档](https://learn.microsoft.com/en-us/windows/powertoys/fancyzones) 为交互参考，根据 2–4 窗口和保比例约束自行实现。
2. **实例**：用[雷电官方 CLI 说明](https://www.ldplayer.net/support/introduction-to-ldplayer-command-line-interface.html)设计验证，不能把文档中的 `list2` 样例当成 `14.0.39.0` 的实际输出。
3. **同步**：用[雷电内置同步器说明](https://www.ldplayer.net/support/introduction-to-synchronizer.html)设计真机对照；该说明不证明有供外部应用启停同步的公开接口。scrcpy 只供研究，是否引入等 T1 结果。
4. **复用审计**：任何源码、资源或依赖进入项目之前，记录仓库和固定提交、具体文件、许可证和声明、修改内容及传递依赖；核对实际文件授权与项目分发条件，随源代码与构建产物保留必要声明。未确认授权的候选只作功能对照。

当前未复制代码、下载第三方二进制或安装依赖；没有验证任何项目可直接作为雷电 14 同步后端。