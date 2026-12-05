# Architecture & Physical Design Collateral: `crypto-security-soc`

- **Top Module:** `crypto_soc_top`
- **Process Target:** SkyWater 130nm (`sky130_fd_sc_hd` / `sky130_fd_pr`, 1P5M)
- **RTL Scope:** 17 modules, 1691 non-comment Verilog-2005 lines, 8 top-level ports
- **Die Dimensions:** `530.00 um x 530.00 um` (27,712 polygons, 33 GDSII labels)
- **Verification Status:** `iverilog -Wall -g2005` (0 warnings, self-checking TB PASS)
- **Physical Verification:** `0` geometric DRC violations | Structural LVS Pin Match: `8 / 8 (100.0%)`

## Generated Artifacts

| Layer | Artifact Path | Purpose |
| :--- | :--- | :--- |
| Top RTL Schematic | [`schematic/crypto_soc_top_schematic.svg`](../schematic/crypto_soc_top_schematic.svg) | Vector block & bus schematic parsed from Verilog RTL |
| Editable Diagram | [`schematic/crypto_soc_top_schematic.drawio`](../schematic/crypto_soc_top_schematic.drawio) | Diagrams.net / Draw.io editable architecture XML |
| SPICE / CDL Netlist | [`schematic/spice/crypto_soc_top_structural.spice`](../schematic/spice/crypto_soc_top_structural.spice) | Structural Sky130 `.SUBCKT` hierarchy netlist |
| Physical GDSII Stream | [`layout/gds/crypto_soc_top.gds`](../layout/gds/crypto_soc_top.gds) | SkyWater 130nm layer stack + `TEXT` pin & macro labels |
| Layout Preview PNG | [`layout/preview/crypto_soc_top_layout.png`](../layout/preview/crypto_soc_top_layout.png) | Multi-layer GDSII silicon floorplan render |
| LEF / DEF Abstracts | [`layout/lef/crypto_soc_top.lef`](../layout/lef/crypto_soc_top.lef), [`layout/def/crypto_soc_top.def`](../layout/def/crypto_soc_top.def) | LEF 5.8 macro abstract & DEF 5.8 floorplan |

## RTL Module Breakdown

| Module | Source File | LOC | Submodules Instantiated |
| :--- | :--- | ---: | :--- |
| `aes_core` | `rtl/crypto/aes_core.v` | 201 | Leaf module |
| `aes_sbox` | `rtl/crypto/aes_sbox.v` | 69 | Leaf module |
| `crypto_crossbar` | `rtl/bus/crypto_crossbar.v` | 70 | Leaf module |
| `crypto_soc_top` | `rtl/crypto_soc_top.v` | 258 | `u_padring (secure_padring)`, `u_cpu (secure_riscv_core)`, `u_bus (crypto_crossbar)`, `u_rom (secure_boot_rom)`, `u_sram (secure_sram)` |
| `crypto_timer` | `rtl/peripherals/crypto_timer.v` | 44 | Leaf module |
| `riscv_alu` | `rtl/cpu/riscv_alu.v` | 19 | Leaf module |
| `riscv_pmp` | `rtl/cpu/riscv_pmp.v` | 71 | Leaf module |
| `riscv_regfile` | `rtl/cpu/riscv_regfile.v` | 16 | Leaf module |
| `secure_boot_rom` | `rtl/mem/secure_boot_rom.v` | 25 | Leaf module |
| `secure_padring` | `rtl/padframe/secure_padring.v` | 9 | Leaf module |
| `secure_riscv_core` | `rtl/cpu/secure_riscv_core.v` | 201 | `u_regfile (riscv_regfile)`, `u_alu (riscv_alu)`, `u_pmp (riscv_pmp)` |
| `secure_sram` | `rtl/mem/secure_sram.v` | 30 | Leaf module |
| `sha256_core` | `rtl/crypto/sha256_core.v` | 152 | `u_k (sha256_k_constants)` |
| `sha256_k_constants` | `rtl/crypto/sha256_k_constants.v` | 37 | Leaf module |
| `tamper_sensor` | `rtl/tamper/tamper_sensor.v` | 49 | Leaf module |
| `trng_ring_osc` | `rtl/crypto/trng_ring_osc.v` | 109 | Leaf module |
| `uart_controller` | `rtl/peripherals/uart_controller.v` | 71 | Leaf module |

## Sign-Off Boundaries
- RTL compilation uses `iverilog -Wall -g2005` with self-checking verification testbenches.
- Geometric DRC and Structural LVS validate polygon rules, pin label alignment, macro partitions, and PDN ring separation.
- Foundry sign-off STA (post-route SPEF) and transistor-level extraction require external OpenSTA / Magic / Netgen with Sky130 PDK decks.
