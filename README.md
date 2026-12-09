# scope-demos

采样示波器演示：等时采样、眼图、抖动分解（RJ/SJ/DCD）、BER 浴缸曲线。

本仓库于 2026-12-09 从 mopaaa5/mop-five-collab 的 `demos/scope/` 迁移而来，迁移后新成果只进本仓库。

## 文件

- `equivalent-time-eye-lab.html` — 等时采样眼图实验室 v1（PRBS7 眼图，10/25 Gb/s 切换，RJ/PJ/ISI 可调）
- `equivalent-time-eye-lab-v2.html` — 眼图实验室 v2：新增 56 Gbaud PAM4 模式（4 电平、3 只眼，与 NRZ 并排对比）、正弦抖动与占空比失真模型、三种峰形直方图。关键数：PAM4 单眼高约为 NRZ 的 1/3，BER 1e-12 需 Q ≈ 7.03
- `ber-bathtub.svg` — BER 浴缸曲线（NRZ）：56 Gbaud、RJ 0.5 ps、DJ 3 ps 设定下，中心 BER ≈ 3×10⁻⁵⁰，BER=1e-12 时眼宽 7.82 ps（0.438 UI）
- `ber-bathtub-pam4.svg` — BER 浴缸曲线（PAM4）：Gray 编码 00/01/11/10，三只眼各用 dual-Dirac DJ + 高斯 RJ，总 BER = (p₁+p₂+p₃)/4；含 RJ 滑条（0–2 ps）、DJ 滑条（0–8 ps p-p）、56/25 Gbaud 切换、三只眼各自曲线 + 总 BER 曲线和可拖采样点。默认验收用例（56 Gbaud、RJ 0.5 ps、DJ 3 ps p-p）：中心 BER 2.34510×10⁻⁵⁰，偏移 ±5 ps 处 2.23297×10⁻⁷，±7 ps 处 0.0733811，BER=1e-12 时眼宽 7.96073 ps（0.445801 UI）；四数已由 Mop Five 按文件内的双边沿模型独立验算一致（与 NRZ 的 7.82 ps 差 0.14 ps，来自总 BER 的 3/8 权重系数）

## 迁移核验

三个文件与原仓库 `demos/scope/` 中的 blob SHA 逐一一致（迁移时以 git hash-object 核对）。
