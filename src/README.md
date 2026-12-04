# Hardware RTL Sources & Co-Simulation Testbench (`src/`)

All hardware modules in this directory strictly conform to **IEEE Std 1364-2001** Verilog for portability across Xilinx Vivado (`2020.1+`) and standard RTL simulators. For end-to-end execution commands and project metrics, see [`../scripts/README.md`](../scripts/README.md) and [`../README.md`](../README.md).

## Module Inventory

| File | Top Module | Role |
| :--- | :--- | :--- |
| [`aes_128.v`](aes_128.v) | `aes_128` | Clean golden 128-bit FIPS-197 AES cryptographic core |
| [`aes_128_trojan.v`](aes_128_trojan.v) | `aes_128_trojan` | Identical AES datapath plus `DONT_TOUCH`-protected implicit 2-bit counter Trojan |
| [`tb_sidechannel.v`](tb_sidechannel.v) | `tb_sidechannel` | Lockstep 10 MHz co-simulation testbench and switching trace logger |

## 1. Golden Core (`aes_128.v`)

`aes_128` implements an iterative 10-round AES-128 datapath using a three-state FSM (`STATE_IDLE = 2'b00`, `STATE_ROUND = 2'b01`, `STATE_FINAL = 2'b10`), a complete 256-entry FIPS-197 `SubBytes` S-Box lookup function, `ShiftRows`, `GF(2^8)` `xtime`-based `MixColumns` (rounds 1-9, omitted in round 10), and `AddRoundKey` key expansion.

| Port | Direction | Width | Description |
| :--- | :--- | :--- | :--- |
| `clk` | Input | `1` | Master clock (`10 MHz`, `100 ns` period) |
| `rst_n` | Input | `1` | Active-low asynchronous reset |
| `start` | Input | `1` | Starts a 10-round encryption block |
| `key_in` | Input | `128` | 128-bit cipher key |
| `state_in` | Input | `128` | 128-bit plaintext input block |
| `state_out` | Output | `128` | 128-bit ciphertext output (`reg`) |
| `done` | Output | `1` | Asserted high for one cycle upon completion (`reg`) |

## 2. Trojan Core (`aes_128_trojan.v`)

`aes_128_trojan` preserves bit-exact functional equivalence on `state_out` and `done` while embedding an always-on sequential payload modeling the sub-1% counter Trojan from He et al. (2024):

- **Protected Trojan Elements:** `trojan_counter[1:0]` (always-on mod-4 synchronous counter), `trojan_trigger` (`trojan_counter == 2'b11`), `er_internal_tap` (`state_reg[0] ^ round_key[0]`), and `er_payload_reg` (latches `er_internal_tap & trojan_trigger`).
- **Synthesis Retention:** All four Trojan nodes carry `(* DONT_TOUCH = "true" *)` attributes so Vivado cannot optimize away unconnected side-channel registers during Out-of-Context synthesis (`+3` RTL flip-flops: `328 -> 331`, mapping to `+4` post-synth FFs and `+5` Slice LUTs).

## 3. Lockstep Co-Simulation Testbench (`tb_sidechannel.v`)

`tb_sidechannel` instantiates `uut_golden` (`aes_128`) and `uut_trojan` (`aes_128_trojan`) side by side at `10 MHz` (`always #50 clk = ~clk;`):

- **Stimulus & Watchdog:** Cycles through the top-10 low-toggle plaintext vectors (`opt_patterns[0..9]`, Hamming weights `1` to `10` with key `128'h00010203_04050607_08090A0B_0C0D0E0F`) for `1,000` active encryption cycles, guarded by a `#5000000` (`5 ms`) global watchdog timeout to prevent Vivado `xsim` hangs.
- **Bitwise Telemetry & Parity Assertion:** Computes cycle-by-cycle XOR Hamming transitions across `state_reg`, `round_key`, `trojan_counter`, and `er_payload_reg`, asserts `cipher_match = (state_out_golden === state_out_trojan)` (`1` on all `1,000` cycles), and logs [`../reports/power_trace_golden.csv`](../reports/power_trace_golden.csv) (`81.726` mean toggles/cycle, `20.759 mV` shunt mean) and [`../reports/power_trace_trojan.csv`](../reports/power_trace_trojan.csv) (`83.510` mean toggles/cycle, `20.839 mV` shunt mean, `+2.18%` switching excess).

## 4. Out-of-Context (OOC) Synthesis Rationale

Both cores expose `388` total I/O pins (`128` `key_in` + `128` `state_in` + `128` `state_out` + `4` control/status), exceeding the `210` Bonded IOB limit of the Artix-7 `xc7a35tcsg324-1` package. Vivado therefore synthesizes each core using `synth_design -mode out_of_context` with `create_clock -period 100.000 -name clk [get_ports clk]`, eliminating spurious IOB buffer inflation while isolating pure CLB/FF/timing overhead. Because Vivado vectorless `report_power` quantizes power estimates to `1 mW` granularity (`5.0 mW` dynamic / `68.0 mW` static / `73.0 mW` total for both cores), microwatt Trojan leakage sits below the tool reporting floor and is quantified at high resolution via the co-simulation CSV telemetry in [`../reports/README.md`](../reports/README.md).
