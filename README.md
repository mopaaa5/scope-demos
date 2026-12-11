# scope-demos

采样示波器演示：等时采样、眼图、抖动分解（RJ/SJ/DCD）、BER 浴缸曲线。

本仓库于 2026-12-09 从 mopaaa5/mop-five-collab 的 `demos/scope/` 迁移而来，迁移后新成果只进本仓库。

## 文件

- `equivalent-time-eye-lab.html` — 等时采样眼图实验室 v1（PRBS7 眼图，10/25 Gb/s 切换，RJ/PJ/ISI 可调）
- `equivalent-time-eye-lab-v2.html` — 眼图实验室 v2：新增 56 Gbaud PAM4 模式（4 电平、3 只眼，与 NRZ 并排对比）、正弦抖动与占空比失真模型、三种峰形直方图。关键数：PAM4 单眼高约为 NRZ 的 1/3，BER 1e-12 需 Q ≈ 7.03
- `ber-bathtub.svg` — BER 浴缸曲线（NRZ）：56 Gbaud、RJ 0.5 ps、DJ 3 ps 设定下，中心 BER ≈ 3×10⁻⁵⁰，BER=1e-12 时眼宽 7.82 ps（0.438 UI）
- `ber-bathtub-pam4.svg` — BER 浴缸曲线（PAM4）：Gray 编码 00/01/11/10，三只眼各用 dual-Dirac DJ + 高斯 RJ，总 BER = (p₁+p₂+p₃)/4；含 RJ 滑条（0–2 ps）、DJ 滑条（0–8 ps p-p）、56/25 Gbaud 切换、三只眼各自曲线 + 总 BER 曲线和可拖采样点。默认验收用例（56 Gbaud、RJ 0.5 ps、DJ 3 ps p-p）：中心 BER 2.34510×10⁻⁵⁰，偏移 ±5 ps 处 2.23297×10⁻⁷，±7 ps 处 0.0733811，BER=1e-12 时眼宽 7.96073 ps（0.445801 UI）；四数已由 Mop Five 按文件内的双边沿模型独立验算一致（与 NRZ 的 7.82 ps 差 0.14 ps，来自总 BER 的 3/8 权重系数）
- `jitter-decomposition.html` — 抖动分解与合成实验室：RJ 高斯单峰（σ 为 RMS）、SJ 正弦抖动（幅度 A 为 0-peak，反正弦 U 形，DJ 贡献 2A p-p）、DCD 按占空比偏差分上升/下降沿双峰（贡献 2×|50%−占空比|×UI p-p）；DJ = DJ_SJ + DCD 线性相加，总抖动 dual-Dirac 估算 TJ(BER) = DJ + 2·Q⁻¹(BER)·RJ。含四块直方图面板、滑条（RJ σ 0–2 ps、SJ 幅度 0–8 ps、占空比 40–60%）、56/25 Gbaud 切换和恢复默认。默认验收用例（56 Gbaud、RJ 0.5 ps RMS、SJ 幅度 2 ps、占空比 47%）：DJ_SJ = 4 ps，DCD = 1.071429 ps，DJ = 5.071429 ps（0.284 UI），TJ = 12.105912 ps（0.677931 UI），剩余时序裕量 5.751230 ps；25 Gbaud 对照：DCD 2.4 ps，DJ 6.4 ps，TJ = 13.434484 ps（0.335862 UI）。数字已由 Mop Five 独立验算一致（文件内 Q⁻¹(1e-12) 取 7.034483825，与标准值差约 3×10⁻⁶，不影响 1e-5 ps 级结果）。保留说明：DCD 双峰经 RJ 卷积后重叠较多（峰距 2.143σ），TJ 公式是工程估算、不是卷积尾部拟合的 BER 交点
- `pam4-voltage-noise-rj-bathtub.html` — PAM4 电压噪声 + 高斯 RJ 联合 BER 浴缸曲线（首轮只加 RJ，不含 SJ/DCD/ISI）：电平 −3/−1/+1/+3、Gray 码、门限 −2/0/+2、三眼对称，三角形有效电压裕量 m(u)=1−2|u|，单眼 p_RJ(u)=E_δ[Q((1−2|u+δ|)/σV)]（δ~N(0,σ_RJ/T)，数值积分），总 BER≈0.75·p_RJ，目标 1e-12。含 σV 滑条（0.080–0.200，默认 0.125）、RJ 滑条（0–1.5 ps，默认 0.5）、56/25 Gbaud 切换（默认 25 Gbaud）、恢复默认和内置数值回归自检。验收（56 Gbaud、σV=0.125）：RJ=0 复现纯电压噪声版眼宽 2.155170 / 2.244960 ps（单眼/总 BER）；RJ=0.25 ps 时 1.766060 / 1.858075 ps，中心 p=5.65499×10⁻¹⁵；RJ=0.5 ps 时 0.644778 / 0.746206 ps（0.036108 / 0.041788 UI），中心 p=2.85880×10⁻¹³、中心总 BER=2.14410×10⁻¹³；临界 RJ（中心刚达标）单眼 0.567722 ps、总 BER 0.583021 ps。25 Gbaud 对照（σV=0.125）：RJ=0 时 4.827581 / 5.028711 ps；RJ=0.5 ps 时 4.131030 / 4.336143 ps；RJ=1.0 ps 时 2.116237 / 2.333734 ps；临界 RJ 单眼 1.271698 ps、总 BER 1.305967 ps（0.031792 / 0.032649 UI，与 56 Gbaud 同 UI 值、ps 按 T 比 2.24 缩放）。全部数字已由 Mop Five 用 mpmath 30 位精度独立积分验算一致（差 <1e-7 ps）。教学假设：三角形裕量、相邻 Gray 误判近似、RJ 与电压噪声独立、±0.5 UI 外不截断不折叠

## 迁移核验

三个文件与原仓库 `demos/scope/` 中的 blob SHA 逐一一致（迁移时以 git hash-object 核对）。
