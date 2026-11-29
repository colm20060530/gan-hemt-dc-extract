# GaN HEMT DC Extract

Silvaco Atlas 仿真 deck，用于 AlGaN/GaN HEMT 的直流特性、栅脉冲瞬态与关态耐压提取。

## 文件

| 文件 | 说明 |
| --- | --- |
| `gan_hemt_dc_extract.in` | Atlas 输入 deck，1589 行，共 19 个 `go atlas` 仿真块 |

## 器件结构

- **衬底**：4H-SiC（y = 1.12 – 501.12 µm）
- **GaN 缓冲层**：y = 0.22 – 1.12 µm，背景掺杂 1e13 cm⁻³，受主陷阱 E=1.0 eV / 1e18 cm⁻³
- **GaN 沟道**：y = 0.12 – 0.22 µm，掺杂 1e15 cm⁻³
- **AlGaN 势垒**：y = 0.10 – 0.12 µm，Al 组分 0.25
- **钝化层**：nitride insulator，y = 0 – 0.10 µm
- **电极**：source（x 0.00–0.50）、gate（x 1.50–2.00，功函数 5.0 eV）、drain（x 4.00–4.50），单位 µm
- **源漏注入**：Gaussian 2.8e18 cm⁻³，peak 0.133 µm，特征长度 0.025 µm
- **极化电荷**：`interface s.s charge=-1.6977e13`（AlGaN/GaN 界面）
- **网格**：势垒与 2DEG 界面加密至 1 nm，衬底方向放宽至 40 µm

## 物理模型

```
models srh fermi fldmob temp=300
mobility albrct.n
model polarization calc.strain polar.scale=0.8
method newton trap maxtrap=12
```

栅反偏块额外启用 `ust / ust.bl`（隧穿）与 `d.tunnel=3e-6`，并对栅接触开 `surf.rec`。

## 仿真内容（19 块）

| 组 | 数量 | 内容 | 输出日志 |
| --- | --- | --- | --- |
| 转移特性 | 1 | Vds = 1.0 V，Vg −6.0 → 0 V | `hemt_transfer_vds1.log` |
| 输出特性 | 11 | Vgs = 0 / −0.25 … −2.0（步长 0.25）+ Vgs = −6，Vd 0 → 10 V | `hemt_output_vgs_*.log` |
| 栅脉冲瞬态 | 6 | Vds = 1 / 2 / 4 / 6 / 8 / 10 V，从 Vgs=−6 态阶跃至 0，tfinal = 2.1e-7 s | `gatepulse_vds*.log` |
| 关态耐压 | 2 | Vg = −6 V，Vd 10 → 72 V（步长 0.5）接续 72 → 182 V（步长 2） | `gate_reverse_10_72.log`、`gate_reverse_72_182.log` |

第 11 块（Vgs = −6）同时保存 `hemt_vgs_m6_vds1.str` / `hemt_vgs_m6_vds10.str`，作为脉冲与耐压块的 `load ... master` 初态。

## 运行

```text
deckbuild -run gan_hemt_dc_extract.in
```

或直接在 DeckBuild 中打开执行。需要已安装 Silvaco Atlas 并配置许可证。

结果写入 `GaN_DC_Extract_Results/`；重复运行时 deck 会自动把旧目录重命名为 `..._previous_<随机数>`，因此历史结果不会丢失。
