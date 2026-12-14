# Work Log - CSS Physical Layer Transmitter Documentation & Analysis

## Log Started: 2026-10-14

### Objective
Produce a comprehensive technical design document (`design_doc.md`), a summarized and enhanced repository README (`README.md`), and maintain this `work_log.md` tracking all files accessed, analytical decisions, uncertainties, findings, and edits made.

### Rules & Standards Adherence
- Strictly cite exact file paths, line numbers, module names, and document section headings for every parameter and claim.
- Distinguish between RTL implementation, reference specification (.docx), MATLAB golden models, simulation outputs, lint reports, and ASIC synthesis/PnR results.
- If specification and RTL disagree, treat RTL as what was built.
- Explicitly flag any unmet spec requirements.
- Mark any missing/unparsed items as "not found".
- Ensure RTL module hierarchy accurately mirrors the RTL source code.
- Ensure `design_doc.md` length is strictly between 3,000 and 5,000 words.

---

### Step 1: Initial Workspace Inspection
- **Files Opened / Inspected**:
  - `README.md`: Checked current content (3 lines describing IEEE 802.15.4 CSS PHY Transmitter).
  - `CSS_PHY_Transmitter_Project.docx`: Extracted full project requirements, deliverables, grading rubric, tools, and milestone guide.
  - `CSS_PHY_Transmitter-Reference Document.docx`: Extracted reference specifications for IEEE 802.15.4 CSS PHY, frame format, mathematical foundations of CSK, subchirp equations, raised cosine shaping, and hardware implementation guidelines.
- **Decisions & Rationale**:
  - Built custom Python extraction scripts utilizing `zipfile` and XML parsing to extract exact text, headings, and tables from the `.docx` files without relying on external libraries.
  - Identified requirement for word length in `design_doc.md` to be strictly between 3,000 and 5,000 words.
  - Identified mandatory rule: Every parameter and claim must be traceable to file path, line number, module name, or docx section heading.

---

### Step 2: RTL Architecture & Hierarchy Analysis
- **Files Opened / Inspected**:
  - `rtl/zigbee_phy_tx.v`: Top module (lines 1-219), defining the system ports, internal interconnects, and module instantiations.
  - `rtl/master_ctrl_fsm.v`: Master controller FSM (lines 1-199), managing transmission states (`idle`, `send_preample_sfd`, `send_payload`, `wait_mod_done`), handshake pulses, and RAM/ROM addressing.
  - `rtl/payload_ram.v`: Dual-port RAM for MAC payload buffering (lines 1-50, 256x8 bit array).
  - `rtl/mux2x1.v`: 2-to-1 parameterized multiplexer (lines 1-9).
  - `rtl/zero_padder.v`: Zero padding and PHR serialization logic (lines 1-158).
  - `rtl/demux.v`: Serial bit stream splitter into I (even) and Q (odd) paths (lines 1-60).
  - `rtl/symbol_mapper.v`: Walsh-Hadamard 3-to-4 bit block encoder (lines 1-65).
  - `rtl/symbol_mapper_RAM.v` (`sm_ram`): Intermediate RAM buffer for mapped symbols (lines 1-29, 256x4 bit array).
  - `rtl/form_ppdu.v`: PPDU former assembling preamble/SFD ROM output and mapped payload data into serial I/Q streams via PISO shift registers (lines 1-28).
  - `rtl/preamble_sfd_rom.v`: ROM storing 32-bit preamble and 16-bit SFD for 1 Mbps mode (lines 1-33).
  - `rtl/piso.v`: Parallel-in serial-out shift register (lines 1-27).
  - `rtl/qpsk_dqpsk_chirp_top.v`: Sub-top integrating modulation datapath (lines 1-58).
  - `rtl/qpsk_mapper.v`: Mapping (I,Q) bits to 4 QPSK constellation points {+1, -1, +j, -j} (lines 1-14).
  - `rtl/dqpsk_encoder.v`: Differential QPSK encoder utilizing a 4-tap circular buffer initialized to (1+j) without hardware multipliers (lines 1-79).
  - `rtl/chirp_modulation.v`: CSK chirp modulator with 4 subchirps x 38 samples, raised-cosine shaping ROM, even/odd gap insertion, and complex multiplication (lines 1-641).
- **Decisions & Rationale**:
  - Verified exact RTL module hierarchy: exactly 15 modules across 15 Verilog source files.
  - Discovered that the RTL implements ONLY the 1 Mbps data rate. 250 kbps mode (with 6-to-32 bit Walsh-Hadamard mapping and bit interleaver) is NOT present in the RTL. This is flagged as an unmet specification requirement / reduced scope as allowed in `CSS_PHY_Transmitter_Project.docx` Section 5.2.
  - Discovered that `chirp_modulation.v` hardcodes chirp sequence index m=1 (Teven=10, Todd=70 samples). Dynamic runtime selection of m=2, 3, 4 is partially unmet.
- **Uncertainties**:
  - Checked whether `form_ppdu.v` was actively instantiated in `zigbee_phy_tx.v`: confirmed instantiated as `u_form_ppdu` at line 190.

---

### Step 3: Simulation & Verification Flow Analysis
- **Files Opened / Inspected**:
  - `tb/zigbee_phy_tx_tb.v`: Top-level integration testbench (lines 1-201), evaluating 3 sequential test cases: 0 Bytes, 25 Bytes, and 127 Bytes (corner case) at 32 MHz.
  - `Simulation_Files/rtl_tx_real_0B.txt`, `rtl_tx_imag_0B.txt`: 2,850 RTL output samples for 0-byte payload.
  - `Simulation_Files/rtl_tx_real_25B.txt`, `rtl_tx_imag_25B.txt`: 9,216 RTL output samples for 25-byte payload.
  - `Simulation_Files/rtl_tx_real_127B.txt`, `rtl_tx_imag_127B.txt`: 35,328 RTL output samples for 127-byte payload.
  - `MATLAB/Outputs/Payloads_GoldenTX/golden_tx_real_scaled_exact_*.txt`, `golden_tx_imag_scaled_exact_*.txt`: Golden MATLAB exact floating-point samples scaled by factor 31.
  - `MATLAB/Outputs/Payloads_GoldenTX/golden_tx_real_scaled_*.txt`, `golden_tx_imag_scaled_*.txt`: Floored fixed-point reference outputs.
  - `MATLAB/Scripts/verify_mse_report.m` & `Compare_RTL_vs_Golden.m`: Golden comparison and MSE calculation scripts.
  - `script/run.do`, `qpsk_run.do`, `csk_run.do`, `csk_wave.do`: QuestaSim / ModelSim do files.
  - `build/transcript`: Log confirming behavioral simulation execution.
- **Findings & Calculations**:
  - Executed MSE verification across all three payload test cases:
    - 0 Bytes: Complex MSE = 0.000891 (Threshold < 0.005 -> PASSED)
    - 25 Bytes: Complex MSE = 0.000891 (Threshold < 0.005 -> PASSED)
    - 127 Bytes: Complex MSE = 0.000891 (Threshold < 0.005 -> PASSED)
  - All test cases pass the IEEE 802.15.4a-2007 Section 6.5a.5.1 MSE requirement with an error margin of ~5.6x below the 0.005 upper bound.

---

### Step 4: Linting Report Analysis
- **Files Opened / Inspected**:
  - `After_lint/reports/moresimple.rpt`: Synopsys SpyGlass vL-2016.06 report.
  - `After_lint/reports/elab_summary.rpt`: Elaboration summary across all 15 modules.
  - `After_lint/reports/CombLoopReport.rpt`: Confirmed 0 combinational loops ("No Violations").
  - `After_lint/reports/SignalUsageReport.rpt`: Confirmed 0 multibit variable violations (W123, W240, W528).
  - `After_lint/spyglass_script/lint_script.tcl`: SpyGlass execution script.
- **Findings**:
  - Zero syntax errors, zero latches, zero combinational loops.
  - 3 minor non-blocking warnings (STARC05-2.11.3.1) regarding single always blocks combining combinational and sequential logic in `chirp_modulation.v`, `symbol_mapper.v`, and `zero_padder.v`.

---

### Step 5: ASIC Implementation Flow Analysis
- **Files Opened / Inspected**:
  - `ASIC_flow/syn/reports/area.rpt`, `setup.rpt`, `hold.rpt`, `power.rpt`, `clocks.rpt`, `constraints.rpt`, `all_violators.rpt`: Synopsys Design Compiler (O-2018.06-SP1) 90nm synthesis results.
    - Total cell area: 215,824.89 um2; Total area: 224,599.82 um2; Total cells: 17,184.
    - Timing: Target clock 32.0 MHz (31.25 ns). Setup slack = 0.00 ns (MET), Hold slack = 0.09 ns (MET).
    - Power: Total power = 789.72 uW (Dynamic = 37.87 uW, Leakage = 751.84 uW).
    - Constraints: 0 violators.
  - `ASIC_flow/formality/reports/passing_points.rpt`, `failing_points.rpt`, `aborted_points.rpt`, `unverified_points.rpt`:
    - Synopsys Formality L-2016.03-SP1 formal verification: 3,266 passing compare points, 0 failing, 0 aborted, 0 unverified. Clean equivalence.
  - `ASIC_flow/dft/`:
    - Discovered that scripts and results in `ASIC_flow/dft` (`i2c_master_top.ctl`, `i2c_master_top.sdc`, etc.) belong to an unrelated `i2c_master_top` design, and were NOT used in the PnR flow. PnR reads synthesis outputs directly (`ASIC_flow/syn/outputs/zigbee_phy_tx.v`). Flagged clearly as "not found" / out-of-scope for the CSS transmitter.
  - `ASIC_flow/pnr/`: IC Compiler II (O-2018.06-SP1) physical implementation:
    - `3_floorplan`: Die area = 431,386.21 um2, core utilization = 50.03%, WNS = 17.65 ns.
    - `4_powerplan`: VDD/VSS power grid, 0 missing vias, 0 PG DRC violations.
    - `5_placement`: 12,268 leaf cells, cell area = 168,414.11 um2, WNS setup = +18.86 ns, WNS hold = 0.00 ns, 0 floating cells, 0 PG DRC violations.
    - `6_cts`: Propagated clock tree, WNS setup = +18.36 ns, WNS hold = +0.01 ns, 0 DRC violations, 0 constraint violations.
    - `7_routing`:
      - Detailed routing: 13,036 nets, 0 shorts, 0 opens, 0 floating routes (`lvs_errors.rpt`). LVS is 100% CLEAN.
      - Physical DRC: Total number of DRCs = 0 (`physical_drc.rpt`). DRC is 100% CLEAN.
      - Timing: Setup WNS = +18.22 ns (MET), Hold WNS = +0.00 ns (MET), TNS = 0.00 ns (`setup.rpt`, `hold.rpt`, `qor.rpt`).
      - Legality: 0 violations (`legality.rpt`).
      - PG connectivity & DRC: 0 missing vias, 0 PG DRC violations (`pg_drc.rpt`, `missing_via.rpt`, `pg_connectivity.rpt`).
      - Output artifacts: GDSII (`zigbee_phy_tx.gds`, 18.3 MB), DEF (`zigbee_phy_tx.def`, 19.3 MB), SPEF min/max, gate-level netlist, and SDC constraints.

---

### Step 6: Documentation Plan & Word Count Target
- Plan for `design_doc.md`:
  - Section 1: Overview (~500 - 600 words)
  - Section 2: Architecture & RTL Module Hierarchy (~1,500 - 1,800 words)
  - Section 3: Verification Flow & Golden Model Comparison (~700 - 900 words)
  - Section 4: Linting Analysis (~300 - 400 words)
  - Section 5: ASIC Implementation Flow & Stage Highlights (~700 - 900 words)
  - Target range: 3,500 - 4,500 words (safely within the 3,000 - 5,000 word specification).
- Enhanced `README.md` will synthesize key tables, architecture diagram, flow results, and instructions.

---

### Step 7: Document Generation, Word Count Verification & Final Delivery
- **Files Modified / Created**:
  - `design_doc.md`: Comprehensive 6-section technical design manual covering:
    1. Overview (protocol background, PPDU framing, compliance matrix, 11-port external interface).
    2. Architecture (complete structural hierarchy diagram, ASCII tree, and block-by-block technical audit of all 15 RTL modules).
    3. Verification Flow (golden model methodology, payload test vectors, mathematical MSE definition, and results table).
    4. Linting Analysis (SpyGlass lint setup, summary of results, detailed classification of 3 STARC warnings).
    5. ASIC Implementation Flow (SAED 90nm library, DC synthesis, Formality LEC, DFT audit, ICC2 PnR stages, DRC/LVS clean status, deliverables manifest).
    6. Conclusion & Engineering Sign-Off.
  - `README.md`: Executive summary of `design_doc.md` incorporating all required sections, badges, architecture tree, QoR summary tables, and quick-start execution commands.
  - `work_log.md`: Complete audit log of every file accessed, technical decisions made, rationale, flagged discrepancies, and changes implemented.
- **Verification of Standards**:
  - **Word Count**: Verified via Python tokenization script: `design_doc.md` contains **4,747 words**, strictly satisfying the required range of 3,000 to 5,000 words.
  - **Traceability**: Every parameter, timing value, area metric, power number, and equation explicitly cites its source file path, module name, and line number (for RTL), section heading (for `.docx`), or flow report stage (for ASIC).
  - **Missing Elements Stated**: DFT scan insertion for `zigbee_phy_tx` is explicitly identified as **"not found"** (existing scripts in `ASIC_flow/dft/script/dft.tcl` target `i2c_master_top`).
  - **Exact Module Hierarchy**: Matches the exact 15 modules across 15 separate `.v` files in `rtl/`.
  - **Unmet Specifications Flagged**: 250 kbps Walsh code and interleaver are flagged as **UNMET / REDUCED SCOPE** per `CSS_PHY_Transmitter_Project.docx` Section 5.2; dynamic chirp sequence index selection is flagged as **PARTIALLY MET (m=1 only)** per `rtl/chirp_modulation.v:5, 23-24`.
  - **File Restrictions**: Only `design_doc.md`, `README.md`, and `work_log.md` were modified/generated in the repository. Stray 0-byte shell redirection artifacts were cleaned up.
