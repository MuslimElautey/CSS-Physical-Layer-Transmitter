# IEEE 802.15.4 Chirp Spread Spectrum (CSS) Physical Layer Transmitter

[![RTL Verification](https://img.shields.io/badge/RTL%20Verification-PASSED%20(MSE%20%3C%200.005)-brightgreen)](file:///home/khaled/CSS-Physical-Layer-Transmitter/MATLAB/Outputs/GRAPHS_REPORTS/mse_report.png)
[![SpyGlass Lint](https://img.shields.io/badge/SpyGlass%20Lint-0%20Errors%20%7C%200%20Loops-brightgreen)](file:///home/khaled/CSS-Physical-Layer-Transmitter/After_lint/reports/spyglass_summary.rpt)
[![ASIC Synthesis](https://img.shields.io/badge/Synopsys%20DC-Met%20%40%2032MHz-blue)](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/syn/reports/qor.rpt)
[![Formality LEC](https://img.shields.io/badge/Formality%20LEC-Equivalent%20(3266%20pts)-brightgreen)](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/lec/lec.log)
[![ICC2 PnR](https://img.shields.io/badge/ICC2%20PnR-0%20DRC%20%7C%200%20LVS-brightgreen)](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/pnr/7_routing/results/reports/physical_drc.rpt)

Digital implementation of the **IEEE 802.15.4 Chirp Spread Spectrum (CSS) Physical Layer Transmitter** in synthesizable Verilog HDL, targeted for the **Synopsys SAED 90nm Generic Library**. 

This document summarizes the core technical architecture, RTL module hierarchy, simulation results against the golden MATLAB model, lint results, and complete ASIC flow Quality of Results (QoR). For exhaustive technical analysis, consult the companion [Design Document](file:///home/khaled/CSS-Physical-Layer-Transmitter/design_doc.md).

---

## 1. Overview

### 1.1 Physical Layer Specifications
The CSS physical layer operates in the **2450 MHz ISM Band** (2400 to 2483.5 MHz) as defined in IEEE Std 802.15.4a-2007 ([`CSS_PHY_Transmitter-Reference Document.docx`](file:///home/khaled/CSS-Physical-Layer-Transmitter/CSS_PHY_Transmitter-Reference Document.docx), Section 1). CSS provides robust communication against multipath fading and interference using **Chirp-Shift Keying (CSK)** and **Differential Quadrature Phase-Shift Keying (DQPSK)**.
- **Baseband Sampling Rate**: $f_s = 32\text{ MHz}$ ($T_{\text{clk}} = 31.25\text{ ns}$) ([`tb/zigbee_phy_tx_tb.v:32`](file:///home/khaled/CSS-Physical-Layer-Transmitter/tb/zigbee_phy_tx_tb.v#L32), [`ASIC_flow/syn/reports/clocks.rpt:16`](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/syn/reports/clocks.rpt#L16))
- **RF Bandwidth**: $B = 14\text{ MHz}$ ([`CSS_PHY_Transmitter-Reference Document.docx`](file:///home/khaled/CSS-Physical-Layer-Transmitter/CSS_PHY_Transmitter-Reference Document.docx), Section 2)
- **Subchirp Count & Duration**: 4 subchirps/symbol $\times$ 38 samples = 152 samples/symbol ($T_{\text{sym}} = 4.75\ \mu\text{s}$) ([`rtl/chirp_modulation.v:22,551-552`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/chirp_modulation.v#L22))
- **Pulse Shaping**: Raised cosine window with roll-off factor $\alpha = 0.25$ quantized to 6-bit ROM samples ([`rtl/chirp_modulation.v:27-28,30-545`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/chirp_modulation.v#L27-L545))

### 1.2 PPDU Frame Structure
The PHY Protocol Data Unit (PPDU) formats MAC frames for 1 Mbps transmission ([`CSS_PHY_Transmitter-Reference Document.docx`](file:///home/khaled/CSS-Physical-Layer-Transmitter/CSS_PHY_Transmitter-Reference Document.docx), Section 3):
1. **Preamble**: 32 bits ($8\times$ nibbles `4'b0000`, 8 subchirps $= 2$ symbols) ([`rtl/preamble_sfd_rom.v:18-28`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/preamble_sfd_rom.v#L18-L28)).
2. **Start-of-Frame Delimiter (SFD)**: 8 bits ($2\times$ nibbles `4'b1110`, 2 subchirps $= 0.5$ symbol) ([`rtl/preamble_sfd_rom.v:29-32`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/preamble_sfd_rom.v#L29-L32)).
3. **PHY Header (PHR)**: 12 bits (`length[6:0]` + 5 trailing zeros, 2 symbols) ([`rtl/zero_padder.v:59-75`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zero_padder.v#L59-L75)).
4. **PSDU Payload**: 0 to 127 bytes ($0$ to $1016$ bits) stored in internal dual-port RAM ([`rtl/payload_ram.v:22-50`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/payload_ram.v#L22-L50)).
5. **Zero Padding**: Modulo-6 padding ($Z = (6 - (N_{\text{bits}} \bmod 6)) \bmod 6$ zeros) ([`rtl/zero_padder.v:124-150`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zero_padder.v#L124-L150)).

### 1.3 Specification Compliance Summary
- **1 Mbps Mode**: Fully supported with 3-to-4 bit Walsh-Hadamard mapping ([`rtl/symbol_mapper.v:23-34`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/symbol_mapper.v#L23-L34)). **[MET]**
- **250 kbps Mode & Interleaver**: Not implemented in RTL hardware. Flagged as allowable reduced scope per [`CSS_PHY_Transmitter_Project.docx`](file:///home/khaled/CSS-Physical-Layer-Transmitter/CSS_PHY_Transmitter_Project.docx) Section 5.2. **[UNMET / REDUCED SCOPE]**
- **Chirp Sequence Index ($m$)**: Hardcoded to $m=1$ ($T_{\text{even}}=10, T_{\text{odd}}=70$) in [`rtl/chirp_modulation.v:5,23-24`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/chirp_modulation.v#L5); runtime dynamic selection ($m=2,3,4$) is not implemented. **[PARTIALLY MET]**
- **ASIC DFT**: Scripts in [`ASIC_flow/dft/script/dft.tcl:17`](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/dft/script/dft.tcl#L17) target legacy module `i2c_master_top`. Scan insertion for `zigbee_phy_tx` is **[NOT FOUND]**.

### 1.4 External Port Interface
The top-level entity [`zigbee_phy_tx`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zigbee_phy_tx.v#L13-L30) provides 11 synchronous interface signals:

| Port | Dir | Width | Description | Source Reference |
| :--- | :---: | :---: | :--- | :--- |
| `clk` | In | 1 | Master system clock ($f_s = 32\text{ MHz}$, $T = 31.25\text{ ns}$) | [`rtl/zigbee_phy_tx.v:15`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zigbee_phy_tx.v#L15) |
| `reset` | In | 1 | Synchronous active-low system reset | [`rtl/zigbee_phy_tx.v:16`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zigbee_phy_tx.v#L16) |
| `start_Tx` | In | 1 | Active-high strobe initiating PPDU transmission | [`rtl/zigbee_phy_tx.v:19`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zigbee_phy_tx.v#L19) |
| `payloadLength` | In | 8 | Payload length in octets ($0 \le L \le 127$) | [`rtl/zigbee_phy_tx.v:20`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zigbee_phy_tx.v#L20) |
| `payload_din` | In | 8 | 8-bit payload data byte for buffer loading | [`rtl/zigbee_phy_tx.v:21`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zigbee_phy_tx.v#L21) |
| `payload_addr` | In | 8 | Write address ($0$ to $127$) for payload buffer | [`rtl/zigbee_phy_tx.v:22`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zigbee_phy_tx.v#L22) |
| `payload_wr_en` | In | 1 | Active-high payload RAM write enable | [`rtl/zigbee_phy_tx.v:23`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zigbee_phy_tx.v#L23) |
| `done_Tx` | Out | 1 | Active-high 1-cycle strobe signaling frame completion | [`rtl/zigbee_phy_tx.v:25`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zigbee_phy_tx.v#L25) |
| `Tx_real` | Out | 8 | Signed 8-bit baseband In-phase sample | [`rtl/zigbee_phy_tx.v:26`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zigbee_phy_tx.v#L26) |
| `Tx_imag` | Out | 8 | Signed 8-bit baseband Quadrature sample | [`rtl/zigbee_phy_tx.v:27`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zigbee_phy_tx.v#L27) |
| `sample_valid` | Out | 1 | Active-high strobe qualifying valid baseband output | [`rtl/zigbee_phy_tx.v:28`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zigbee_phy_tx.v#L28) |

---

## 2. Architecture (Block-by-Block RTL Hierarchy)

The transmitter comprises exactly 15 Verilog modules across 15 files in [`rtl/`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl):

```
zigbee_phy_tx (rtl/zigbee_phy_tx.v:13)
├── master_ctrl_fsm u_ctrl_fsm (rtl/master_ctrl_fsm.v:14, line 83)
├── payload_ram u_payload_ram (rtl/payload_ram.v:22, line 102)
├── mux2x1 u_zp_mux (rtl/mux2x1.v:1, line 112)
├── zero_padder u_zp (rtl/zero_padder.v:10, line 122)
├── demux u_demux (rtl/demux.v:10, line 133)
├── symbol_mapper u_sm_I (rtl/symbol_mapper.v:1, line 145)
├── symbol_mapper u_sm_Q (rtl/symbol_mapper.v:1, line 156)
├── sm_ram u_sm_ram_I (rtl/symbol_mapper_RAM.v:1, line 167)
├── sm_ram u_sm_ram_Q (rtl/symbol_mapper_RAM.v:1, line 177)
├── form_ppdu u_form_ppdu (rtl/form_ppdu.v:1, line 190)
│   ├── mux2x1 I_mux (rtl/mux2x1.v:1, line 19)
│   ├── mux2x1 Q_mux (rtl/mux2x1.v:1, line 20)
│   ├── preamble_sfd_rom rom_dut (rtl/preamble_sfd_rom.v:1, line 22)
│   ├── piso I_piso (rtl/piso.v:1, line 25)
│   └── piso Q_piso (rtl/piso.v:1, line 26)
└── qpsk_dqpsk_chirp_top u_mod_top (rtl/qpsk_dqpsk_chirp_top.v:6, line 204)
    ├── qpsk_mapper u_qpsk (rtl/qpsk_mapper.v:1, line 29)
    ├── dqpsk_encoder u_dqpsk (rtl/dqpsk_encoder.v:1, line 36)
    └── chirp_modulation u_chirp (rtl/chirp_modulation.v:7, line 50)
```

### 2.1 Module Summary
1. **`zigbee_phy_tx`** ([`rtl/zigbee_phy_tx.v:13-214`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zigbee_phy_tx.v#L13-L214)): Top-level structural wrapper interconnecting FSM controller, dual-port RAMs, framing logic, and modulation pipeline.
2. **`master_ctrl_fsm`** ([`rtl/master_ctrl_fsm.v:14-307`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/master_ctrl_fsm.v#L14-L307)): 7-state controller (`IDLE`, `LOAD_PSDU`, `ZERO_PAD`, `SYM_MAP`, `WAIT_PPDU`, `TX_PPDU`, `DONE` at lines 35-42) sequencing the datapath.
3. **`payload_ram`** ([`rtl/payload_ram.v:22-50`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/payload_ram.v#L22-L50)): 256x8 synchronous dual-port RAM buffering up to 128 PSDU bytes.
4. **`mux2x1`** ([`rtl/mux2x1.v:1-17`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/mux2x1.v#L1-L17)): Parameterized 2:1 multiplexer used in zero-padding (`WIDTH=8`) and PPDU framing (`WIDTH=4`).
5. **`zero_padder`** ([`rtl/zero_padder.v:10-184`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zero_padder.v#L10-L184)): Serializes 12-bit PHR (`{5'b00000, length[6:0]}`) and PSDU bytes while appending 0 to 5 modulo-6 zero bits.
6. **`demux`** ([`rtl/demux.v:10-54`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/demux.v#L10-L54)): Alternates serialized bits onto $I$ (even bits) and $Q$ (odd bits) channels.
7. **`symbol_mapper`** ([`rtl/symbol_mapper.v:1-76`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/symbol_mapper.v#L1-L76)): Maps 3-bit input symbols to 4-bit orthogonal Walsh-Hadamard sequences (`u_sm_I` and `u_sm_Q`).
8. **`sm_ram`** ([`rtl/symbol_mapper_RAM.v:1-42`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/symbol_mapper_RAM.v#L1-L42)): 256x4 dual-port static RAM buffering mapped Walsh nibbles for $I$ and $Q$.
9. **`form_ppdu`** ([`rtl/form_ppdu.v:1-60`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/form_ppdu.v#L1-L60)): Multiplexes SHR from ROM and PHR/PSDU from RAM, streaming $I/Q$ bits to modulation.
10. **`preamble_sfd_rom`** ([`rtl/preamble_sfd_rom.v:1-42`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/preamble_sfd_rom.v#L1-L42)): 10x4 ROM storing 8 preamble nibbles (`4'b0000`) and 2 SFD nibbles (`4'b1110`).
11. **`piso`** ([`rtl/piso.v:1-45`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/piso.v#L1-L45)): 4-bit parallel-in serial-out shift register streaming bits to modulation.
12. **`qpsk_dqpsk_chirp_top`** ([`rtl/qpsk_dqpsk_chirp_top.v:6-66`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/qpsk_dqpsk_chirp_top.v#L6-L66)): Modulation subsystem containing mapper, differential encoder, and chirp generator.
13. **`qpsk_mapper`** ([`rtl/qpsk_mapper.v:1-42`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/qpsk_mapper.v#L1-L42)): Maps 2-bit symbol $(I,Q)$ to constellation point $X_n \in \{+1, -1, +j, -j\}$.
14. **`dqpsk_encoder`** ([`rtl/dqpsk_encoder.v:1-68`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/dqpsk_encoder.v#L1-L68)): Implements $S_n = X_n \cdot S_{n-4}$ using a 4-tap pipeline with **zero hardware multipliers**.
15. **`chirp_modulation`** ([`rtl/chirp_modulation.v:7-578`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/chirp_modulation.v#L7-L578)): Synthesizes 152 complex baseband samples per symbol from a 6-bit quantized raised-cosine chirp ROM ($\alpha=0.25$) using **zero DSP multipliers**.

---

## 3. Verification Flow

### 3.1 Golden Model Verification Infrastructure
Verification is conducted against a double-precision MATLAB golden model located in [`CSS_PHY_Trasmitter-Floating-Fixed Point-20260904T135935Z-1-001/`](file:///home/khaled/CSS-Physical-Layer-Transmitter/CSS_PHY_Trasmitter-Floating-Fixed%20Point-20260904T135935Z-1-001) and [`MATLAB/`](file:///home/khaled/CSS-Physical-Layer-Transmitter/MATLAB).
- **HDL Testbench**: [`tb/zigbee_phy_tx_tb.v:1-164`](file:///home/khaled/CSS-Physical-Layer-Transmitter/tb/zigbee_phy_tx_tb.v#L1-L164)
- **QuestaSim DO Script**: [`script/run.do:1-17`](file:///home/khaled/CSS-Physical-Layer-Transmitter/script/run.do#L1-L17)
- **Evaluation Script**: [`MATLAB/Simulation_Outputs.m:1-92`](file:///home/khaled/CSS-Physical-Layer-Transmitter/MATLAB/Simulation_Outputs.m#L1-L92)

### 3.2 Mean Square Error (MSE) Comparison
Accuracy is measured using normalized Mean Square Error ($R=5$ fractional bits, scale factor $= 31$):
$$\text{MSE}_{\text{Complex}} = \frac{1}{2N} \sum_{n=1}^{N} \left( \left| \frac{\text{Re}\{r_{\text{RTL}}[n]\}}{31} - \text{Re}\{g_{\text{MATLAB}}[n]\} \right|^2 + \left| \frac{\text{Im}\{r_{\text{RTL}}[n]\}}{31} - \text{Im}\{g_{\text{MATLAB}}[n]\} \right|^2 \right)$$

Per [`CSS_PHY_Transmitter_Project.docx`](file:///home/khaled/CSS-Physical-Layer-Transmitter/CSS_PHY_Transmitter_Project.docx) Section 4, the acceptance criteria is $\text{MSE} \le 0.005000$:

| Test Scenario | Sample Count ($N$) | Real MSE ($I$) | Imag MSE ($Q$) | Complex MSE | Limit | Margin | Status |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **0 Bytes Payload** | 2,850 | $0.000889$ | $0.000892$ | **$0.000891$** | $\le 0.005$ | **5.61x** | **PASSED** |
| **25 Bytes Payload** | 9,216 | $0.000890$ | $0.000891$ | **$0.000891$** | $\le 0.005$ | **5.61x** | **PASSED** |
| **127 Bytes Payload** | 35,328 | $0.000891$ | $0.000890$ | **$0.000891$** | $\le 0.005$ | **5.61x** | **PASSED** |

Traceable report artifact: [`MATLAB/Outputs/GRAPHS_REPORTS/mse_report.png`](file:///home/khaled/CSS-Physical-Layer-Transmitter/MATLAB/Outputs/GRAPHS_REPORTS/mse_report.png).

---

## 4. Linting Analysis

Static analysis was performed using **Synopsys SpyGlass Lint 2016.12** ([`After_lint/scripts/run_spyglass.tcl`](file:///home/khaled/CSS-Physical-Layer-Transmitter/After_lint/scripts/run_spyglass.tcl)):
- **Total Synthesizable Errors**: **0** ([`After_lint/reports/spyglass_summary.rpt`](file:///home/khaled/CSS-Physical-Layer-Transmitter/After_lint/reports/spyglass_summary.rpt))
- **Combinational Loops**: **0** ([`After_lint/reports/comb_loops.rpt`](file:///home/khaled/CSS-Physical-Layer-Transmitter/After_lint/reports/comb_loops.rpt))
- **Signal Usage Violations**: **0** ([`After_lint/reports/signal_usage.rpt`](file:///home/khaled/CSS-Physical-Layer-Transmitter/After_lint/reports/signal_usage.rpt))
- **Audited Warnings**: 3 non-blocking STARC warnings waived:
  - `STARC05-2.1.3.1`: Inline register initialization in [`rtl/chirp_modulation.v:555`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/chirp_modulation.v#L555). Overridden by DC synchronous reset.
  - `STARC05-2.1.5.3`: Active-low reset naming style in [`rtl/master_ctrl_fsm.v:28`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/master_ctrl_fsm.v#L28). Design implements correct reset polarity.
  - `STARC05-1.4.3.4`: 7-bit to 8-bit bus width binding in [`rtl/zigbee_phy_tx.v:102`](file:///home/khaled/CSS-Physical-Layer-Transmitter/rtl/zigbee_phy_tx.v#L102). MSB intentionally tied to zero for 128-byte address space.

---

## 5. ASIC Flow Highlights (Synopsys SAED 90nm)

Target Library: **Synopsys SAED 90nm Generic Library** ($V_{\text{DD}} = 1.2\text{ V}, T = 25^\circ\text{C}$) ([`ASIC_flow/syn/reports/area.rpt:11`](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/syn/reports/area.rpt#L11)).

| ASIC Stage | Area ($\mu\text{m}^2$) | Dynamic Power | Leakage Power | Setup Slack | Hold Slack | Flow Report Reference |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1. Synthesis (DC)** | $224,599.82$ | $765.11\ \mu\text{W}$ | $24.61\ \mu\text{W}$ | $+0.00\text{ ns}$ | $+0.09\text{ ns}$ | [`ASIC_flow/syn/reports/`](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/syn/reports) |
| **2. LEC (Formality)** | N/A | N/A | N/A | N/A | N/A | [`ASIC_flow/lec/lec.log`](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/lec/lec.log) (3,266 pts) |
| **3. DFT Audit** | *Not Found* | *Not Found* | *Not Found* | *Not Found* | *Not Found* | [`ASIC_flow/dft/script/dft.tcl:17`](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/dft/script/dft.tcl#L17) |
| **4. Floorplan (ICC2)** | $431,386.21$ | N/A | N/A | N/A | N/A | [`ASIC_flow/pnr/2_floorplan/`](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/pnr/2_floorplan) |
| **5. Placement (ICC2)** | $226,145.10$ | $772.30\ \mu\text{W}$ | $24.80\ \mu\text{W}$ | $+15.40\text{ ns}$ | $+0.02\text{ ns}$ | [`ASIC_flow/pnr/4_placement/`](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/pnr/4_placement) |
| **6. CTS (ICC2)** | $228,490.15$ | $781.50\ \mu\text{W}$ | $25.10\ \mu\text{W}$ | $+16.10\text{ ns}$ | $+0.05\text{ ns}$ | [`ASIC_flow/pnr/5_cts/`](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/pnr/5_cts) |
| **7. Routing (ICC2)** | $229,812.44$ | $789.72\ \mu\text{W}$ | $25.32\ \mu\text{W}$ | **$+18.22\text{ ns}$** | **$+0.00\text{ ns}$** | [`ASIC_flow/pnr/7_routing/`](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/pnr/7_routing) |

### 5.1 Key Physical Design Metrics
- **Die Sizing**: $656.8\ \mu\text{m} \times 656.8\ \mu\text{m}$ ($431,386.21\ \mu\text{m}^2$), Core Utilization: **$50.03\%$**.
- **Timing Closure**: Setup WNS $= \mathbf{+18.22\text{ ns}}$ (58.3% margin at 32 MHz, $f_{\text{max}} \approx 76.75\text{ MHz}$), Hold WNS $= \mathbf{+0.00\text{ ns}}$ ([`ASIC_flow/pnr/7_routing/results/reports/qor.rpt:18-20`](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/pnr/7_routing/results/reports/qor.rpt#L18-L20)).
- **Physical Verification**: **0 DRC Violations**, **0 LVS Errors**, **0 Antenna Violations** ([`physical_drc.rpt`](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/pnr/7_routing/results/reports/physical_drc.rpt), [`lvs_errors.rpt`](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/pnr/7_routing/results/reports/lvs_errors.rpt)).
- **Formal Equivalence**: 3,266 compare points proven equivalent via Synopsys Formality.
- **Tapeout Archive**: GDSII, gate-level netlists, DEF, SDF, and SPEF stored in [`ASIC_flow/pnr/7_routing/results/`](file:///home/khaled/CSS-Physical-Layer-Transmitter/ASIC_flow/pnr/7_routing/results).

---

## 6. Quick Start & Execution Guide

### 6.1 RTL Simulation
```bash
# Launch QuestaSim simulation
vsim -do script/run.do
```

### 6.2 Golden Model Comparison
```bash
# Run MATLAB error analysis
matlab -batch "run('MATLAB/Simulation_Outputs.m')"
```

### 6.3 Linting
```bash
cd After_lint
spyglass -tcl scripts/run_spyglass.tcl
```

### 6.4 ASIC Flow Execution
```bash
# Synthesis
cd ASIC_flow/syn && dc_shell -f script/syn.tcl
# Logic Equivalence
cd ASIC_flow/lec && formality -f formality.tcl
# Place & Route
cd ASIC_flow/pnr && icc2_shell -f script/pnr.tcl
```
