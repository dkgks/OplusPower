# 欧加电池管家 · OplusPower

面向 OPPO / 一加 / 真我 Root 设备的快充温控、流体云实时显示与电池健康管理模块。

> 本仓库仅用于发布官方刷机包（[Releases](https://github.com/dkgks/OplusPower/releases)），不含源码。  
> 免费仅供个人自用，禁止商用、倒卖、二次打包及去署名分发。

---

## 界面预览

| 实时监控 | 流体云显示 | 电池健康度 | 保护与深放解容 |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/monitor.png" width="190" alt="实时监控" /> | <img src="docs/screenshots/fluid_cloud.png" width="190" alt="流体云显示" /> | <img src="docs/screenshots/health.png" width="190" alt="电池健康度" /> | <img src="docs/screenshots/ddrc.png" width="190" alt="保护与深放解容" /> |

## 主要功能

- **实时功率监控**：双电芯电压/电流高精度监测、功率与温度实时曲线、常见快充协议识别、充放电统计。
- **流体云充电显示**：适配 ColorOS 16+，支持自定义温度圆徽、闪电图标、协议与功率组合，息屏精简防截断，充满自动关闭。
- **温控与安全保护**：亮屏充电提速、过压保护、真实电池温度硬熔断、UFCS 保护及可选深放锁容解除。
- **电池健康估算**：基于物理库仑计积分与系统 SOH 对照，记录 90 天充放电历史并支持全量备份导入。
- **原生控制面板**：附带独立桌面图标，点击直达设置面板，无需 Root 权限。

## 适用环境

- Android 10+，支持 KernelSU / APatch / Magisk（兼容临时 Root）
- 流体云实时显示需 ColorOS 16+

## 安装与使用

1. 前往 [Releases](https://github.com/dkgks/OplusPower/releases) 下载最新的 `OplusPower-v*-arm64.zip`。
2. 在 Root 管理器中刷入并重启即可使用。

> **提示**
> - 如需隐藏桌面图标，请在模块「设置 → 显示桌面图标」中关闭，不影响流体云功能。
> - 请勿在桌面直接卸载附带应用，否则本次开机期间流体云将暂停显示，重启后自动恢复。

## 反馈与授权

- 使用问题可在模块「设置 → 运行日志与上传」中反馈，或提交 [Issue](https://github.com/dkgks/OplusPower/issues)。
- Copyright © 2026 dkgks. All Rights Reserved. 免费仅供个人非商业使用，严禁收费倒卖与二次打包。第三方组件许可详见 [LICENSE](LICENSE)。
