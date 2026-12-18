# SerDes RX Learning Journal

面向多通道 SerDes RX 与 TSMC 28 nm 模拟/混合信号设计的系统化训练记录。

## 训练主题

- AFE（电 RX 与光 RX）：当前重点，模拟 IC 基础、放大器、噪声、反馈、CTLE、TIA 与工程验证
- CDR 与数字环路滤波器
- 半速率 DFE
- Phase Interpolator（PI）
- Data / Phase / Error slicer
- RX clocking
- 模拟与数字校准
- Z 变换、极点零点、稳定性与定点实现

## 目录

每次练习保存在 `training/` 下，文件名格式为：

```text
YYYY-MM-DD-topic.md
```

每场记录依次包含：主问题、回答、点评、递进追问、追问回答和核心总结。

## 进行中

- [AFE 共性基础：小信号带宽与大信号压摆率](training/2026-12-18-afe-slew-rate.md) — 等待主问题回答
- [光 RX AFE：相同 OMA，不同 TIA 过载风险](training/2026-12-16-optical-rx-oma-overload.md) — 等待主问题回答
- [电 RX AFE：Pad/ESD 电容与高频输入匹配](training/2026-12-14-electrical-rx-pad-capacitance.md) — 等待主问题回答
- [AFE 共性基础：电感峰化与增益–带宽约束](training/2026-12-12-afe-shunt-peaking.md) — 等待主问题回答
- [AFE 共性基础：差分失调与共模](training/2026-12-11-afe-dcoc-cmfb.md) — 等待主问题回答
- [光 RX AFE：Slicer 回踢尖峰与采样时刻的残差](training/2026-12-09-optical-rx-slicer-kickback.md) — 等待主问题回答
- [AFE 基础：工艺角与差分对失调](training/2026-12-08-afe-corner-mismatch.md) — 补发 12 月 7 日练习，等待主问题回答
- [PEX 后 16G 时钟 Buffer 异常：项目面试表达](training/2026-10-05-project-pex-clock-buffer-interview.md) — 等待主问题回答
- [CDR 定点量化：小增量与状态保持](training/2026-10-03-cdr-fixed-point-quantization.md) — 等待主问题回答
- [CDR 定点量化与饱和](training/2026-10-02-cdr-quantization-saturation.md) — 等待主问题回答
- [S 参数 NPORT 与被动性](training/2026-09-30-sparameter-nport-passivity.md) — 等待主问题回答
- [PEX 后 16G 时钟链路异常：Debug 面试训练](training/2026-09-26-pex-clock-buffer-debug.md) — 等待主问题回答
- [时钟过零斜率：电压噪声如何变成时间抖动](training/2026-09-11-clock-slope-noise-jitter.md) — 等待主问题回答
- [CDR 环路带宽：从 Kp/Ki 到 MHz](training/2026-09-14-cdr-loop-bandwidth.md) — 等待主问题回答

## 已完成练习

1. [PI 跟踪恒定频偏](training/2026-08-24-pi-frequency-offset-tracking.md)
2. [CDR 为什么需要比例路径和积分路径](training/2026-08-26-cdr-proportional-integral-paths.md)
3. [PI 环路滤波器的即时修正与状态记忆](training/2026-08-28-pi-filter-state-memory.md)
4. [数字累加器与 z=1 极点](training/2026-08-29-digital-accumulator-z1-pole.md)
5. [PI 数字环路滤波器的零点](training/2026-08-31-pi-filter-zero.md)
6. [半速率 DFE 的第一抽头反馈时序](training/2026-09-02-half-rate-dfe-h1-timing.md)
7. [CDR 积分器：小数位不足会发生什么？](training/2026-09-05-cdr-integrator-fractional-bits.md)
8. [CDR 离散闭环：误差差分方程](training/2026-09-07-cdr-closed-loop-difference.md)
9. [CDR 闭环极点与稳定边界：Z 域分析](training/2026-09-13-cdr-closed-loop-poles-stability.md)
10. [AFE 基础：共源放大级的增益与带宽](training/2026-11-21-afe-gain-bandwidth.md) — 主问题 8/10，追问 6.5/10

11. [AFE 基础：源极退化与增益鲁棒性](training/2026-11-23-afe-source-degeneration.md) — 主问题 9.2/10，追问 9/10

12. [电 RX AFE：源极退化 CTLE 的零极点与补偿](training/2026-11-25-ctle-peaking.md) — 主问题 8.8/10，追问 9.5/10

13. [光 RX AFE：电阻反馈 TIA 的输入阻抗与带宽](training/2026-11-30-tia-input-impedance.md) — 已答主问题 8.75/10（第三问经讲解），追问 4.5/10，动态反馈待巩固

14. [光 RX AFE：TIA 有限开环带宽与闭环频率响应](training/2026-12-03-tia-finite-bandwidth.md) — 主问题 7.33/10，追问 4.75/10，动态反馈与阻尼待巩固

15. [AFE 共性基础：噪声谱密度与等效噪声带宽](training/2026-12-04-afe-noise-bandwidth.md) — 主问题 6.17/10，追问 10/10

16. [电 RX AFE：前级增益分配、级联噪声与动态范围](training/2026-12-05-electrical-rx-gain-allocation.md) — 主问题 9/10，追问 10/10

## 已归档训练

- [PEX 时钟 Buffer 异常：Debug 面试训练](training/2026-09-04-pex-clock-buffer-debug-interview.md) — 问题已解决，用户暂不作答
