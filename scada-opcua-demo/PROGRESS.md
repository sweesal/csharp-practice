# scada-opcua-demo · 上位机 + PLC + OPC UA 联动（选做）

> **目标**：把 WPF 上位机和 PLC 通过 OPC UA 连起来。
> **计划周次**：W6（**选做**——10 周方案里时间紧可跳过，Capstone 用 Modbus TCP 即可；切到 20 周时这是必做项）
> **状态**：⬜ 未开始
> **GitHub**：`semi-sde-practice` repo 下的 `scada-opcua-demo/` 子文件夹
> **详细说明**：[../../../projects.md](../../../projects.md#-w6--上位机--plc--opc-ua-联动-scada-opcua-demo)

## 验收清单
- [ ] PLC 端：启用 OPC UA Server，暴露至少 10 个变量（S7-200 SMART 不支持 OPC UA 时，用 Prosys 模拟 server 代替）
- [ ] 上位机端：用 `OPCFoundation.NetStandard.Opc.Ua` 实现 client
- [ ] 浏览节点树并显示在 TreeView
- [ ] 订阅至少 6 个变量，刷新率 100ms，UI 实时显示
- [ ] 至少 2 个变量可双向读写
- [ ] 调用 1 个 Method（如 "Reset"）
- [ ] 安全：用户名密码登录 + Sign&Encrypt 模式

## 进度日志
| 日期 | 进展 / 卡点 |
|---|---|
|  |  |

## 待讨论 / 问题
- 本周时间够不够上这个？不够就跳过，标记为"切 20 周时补"。（每周日复盘时决定）

## 我的笔记
- 
