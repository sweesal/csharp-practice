# hsms-client · HSMS 客户端

> **目标**：第一次和 SECS over TCP 实战，搞定 HSMS 状态机。
> **计划周次**：W5
> **状态**：⬜ 未开始
> **GitHub**：`semi-sde-practice` repo 下的 `hsms-client/` 子文件夹
> **详细说明**：[../../../projects.md](../../../projects.md#-w4--hsms-客户端-hsms-client)

## 验收清单
- [ ] 实现 HSMS state machine：not connected → connected → selected
- [ ] 控制消息：Select.req / Linktest.req / Separate.req 都能正确处理
- [ ] 能发送 S1F1 (Are You There) 并收到 S1F2 应答
- [ ] T3/T5/T6/T7/T8 timer 配置正确
- [ ] 用 secs4net 或 GEM300 simulator 联调成功，附 wireshark 抓包截图

## 进度日志
| 日期 | 进展 / 卡点 |
|---|---|
|  |  |

## 待讨论 / 问题
- 复用 [secs-ii-parser](../secs-ii-parser/PROGRESS.md) 的编解码，还是直接用 secs4net 库？（讨论）

## 我的笔记
- 
