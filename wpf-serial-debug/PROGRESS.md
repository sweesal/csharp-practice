# wpf-serial-debug · WPF 串口工具 (MVVM)

> **目标**：用 WPF + MVVM 做串口调试助手，吃透数据绑定，并加协议解析功能。
> **计划周次**：W3
> **状态**：⬜ 未开始
> **GitHub**：`semi-sde-practice` repo 下的 `wpf-serial-debug/` 子文件夹
> **详细说明**：[../../../projects.md](../../../projects.md#-w3--wpf-串口工具--mvvm-wpf-serial-debug)

> ⚠️ 10 周方案跳过了 WinForms 版，所以这个 WPF 版要**自带基础串口功能**（枚举串口、波特率/数据位/停止位、HEX/ASCII 收发、自动滚动、定时发送、日志保存），不是只做"升级"。

## 验收清单
**基础串口功能（原 WinForms 版下放到这里）**
- [ ] 能枚举本机串口，选择波特率/数据位/停止位/校验位
- [ ] HEX / ASCII 双模式收发切换
- [ ] 接收区自动滚动 + 暂停滚动按钮
- [ ] 支持定时发送（间隔可配置）
- [ ] 接收日志可保存为 txt（带时间戳）
- [ ] 用虚拟串口工具（如 `com0com`）成对联调，自发自收无丢字

**MVVM + WPF 硬要求**
- [ ] 完整 MVVM：View 的 code-behind **零业务逻辑**（只允许构造函数）
- [ ] 所有 ViewModel 实现 `INotifyPropertyChanged`
- [ ] 用 `ICommand` 实现按钮，至少 1 个有 `CanExecute`
- [ ] 至少 1 个 `IValueConverter`
- [ ] 至少 1 个 `DataTemplate` 用于列表项
- [ ] 支持浅色 / 深色主题切换（ResourceDictionary）
- [ ] **协议解析功能**：支持配置帧头/长度位置/CRC，自动按帧拆包

## 进度日志
| 日期 | 进展 / 卡点 |
|---|---|
|  |  |

## 待讨论 / 问题
- 

## 我的笔记
- 
