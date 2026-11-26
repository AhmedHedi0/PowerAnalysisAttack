# Power Analysis Attack on AES-128 (FPGA)

A Python framework for power side-channel analysis of an AES-128 hardware implementation, built
in the Advanced Security Lab at Universität Passau (2025). It captures power traces from an AES
core running on an FPGA, measures trace quality, and recovers the secret key with correlation
power analysis (CPA).

## Result

With 2,000 traces, CPA recovered all 16 bytes of the AES-128 key, and reversing the key schedule
gave back the original base key. This worked both on traces captured with the ChipWhisperer board
(`attack_on_CW_traces.ipynb`) and on traces recorded with an external Rigol MSO5074 oscilloscope
(`attack_on_external_scope_traces.ipynb`). The notebooks keep their outputs, so the results are
visible without running anything.

## Setup

- **Target:** ChipWhisperer CW305 board (Artix-7 FPGA) running an AES-128 core written in Verilog
  (`src/hdl/`), with the bitstream in `out/cw305.bit`.
- **Capture:** ChipWhisperer CW1173 (Lite) capture board, or an external Rigol MSO5074 oscilloscope.
- **Analysis:** Python with NumPy and the ChipWhisperer analysis tools: SNR and noise-to-signal
  ratio to judge trace quality, leakage-window detection, CPA and DPA per key byte, and AES key
  schedule reversal.

## Run the analysis without hardware

The captured traces are in `src/py/data/`, so the attack notebooks run offline:

```sh
pip install -r requirements.txt
jupyter notebook src/py/attack_on_CW_traces.ipynb
```

Capturing new traces (`capture.py`, `external_capture.py`) needs the boards.

## Files

### src/py/capture.py

This Python script provides functions to capture and store traces using the CW305 target and the CW1173 capture board. The FPGA on the CW305 is not programmed with a bitstream through this script, and must be programmed beforehand.

The dataclass `DutIO` contains all data relevant to the computations done in the device-under-test (DUT). As such, the variables and register addresses have to be adjusted to those required in the Verilog design.

The abstract class `DutIOPattern` is a factory base class, and is to be implemented to provide different patterns on how DutIO objects are generated for recording of the traces. For every trace, the capture script calls the `next()` function and passes the generated `DutIO` object to the DUT inputs (e.g. plaintext input and key for a crypto algorithm). As an example, the DutIOTestPattern class provides always the same key to the DUT and random data.

The dataclass `TraceExt` contains the captured traces through the fields:
- `wave` storing the power trace as a numpy array.
- `dut_io` storing the inputs to the DUT used when the respective power trace was recorded.
- `trig_count` the number of triggers the design was active for (translates to the number of clock cycles depending on how `scope.clock.adc_src` is set).

The function `capture_trace` is the brain of the module, controlling the capture process. It uses the `DutIOPattern` implementation to provide inputs to the DUT, triggers the DUT, retrieves and optionally checks the results. Finally, it returns a single trace as a `TraceExt` object.

### src/py/lock_fpga.py

This Python script provides a simple mechanism for managing access to an FPGA device in a multi-user environment. It uses a lock file in `/tmp/fpga_lock.json` to indicate that the FPGA is currently in use. The lock includes the username of the person who created it, the time it was created, and an estimated end time (in hours).

The estimated time is not enforced or automatically checked — it exists purely as information for other users to estimate when the FPGA might become available again, and to notice if someone might have forgotten to release the lock.

**Important:** The lock is purely advisory and does not technically prohibit users from reprogramming or using the FPGA. **Users must always check the lock file before interacting with the FPGA to avoid interrupting someone else’s work.** It is the responsibility of the users to lock and unlock the FPGA appropriately.

#### Usage
| Command                         | Description                                                                 |
|---------------------------------|-----------------------------------------------------------------------------|
| `python fpga_lock.py check`     | Displays the current lock status, including the user, creation time, and estimated end time. |
| `python fpga_lock.py lock <hours>` | Locks the FPGA for the specified number of hours. Prompts to overwrite if a lock from the same user already exists. |
| `python fpga_lock.py unlock`    | Removes the lock file and unlocks the FPGA. Requires confirmation if the lock was created by another user. |

#### Lock Handling Guidelines

If you find that the FPGA is locked by another user and you need access:

- **Check the estimated end time** in the lock file using the `check` command.
- If the estimated end time has **been exceeded by multiple hours** and the lock has likely been forgotten, you may consider removing the lock using the `unlock` command.
- **If the estimated end time has not yet passed**, respect the lock and wait for it to expire, or contact the current user to coordinate.
- When removing a lock that belongs to someone else, the script will ask for confirmation before proceeding.

This lightweight system relies on mutual trust and consideration between users.



### `src/py/attack_on_precaptured_traces.ipynb`

This notebook analyzes **pre-existing ChipWhisperer traces** (no new capture is performed). It loads previously saved `.npy` arrays—typically plaintexts, ciphertexts, key(s), and traces—and runs a basic side‑channel analysis workflow on them. Use this to perform the analysis pipeline offline without connecting hardware.

**Typical inputs**
- `..._0traces.npy` — power traces  
- `..._0textin.npy` — plaintexts  
- `..._0textout.npy` — ciphertexts  
- `..._0keylist.npy` / `..._0knownkey.npy` — key(s)

**What it does**
- Loads trace/IO arrays from disk.  
- Performs exploratory checks (alignment/shape, IO sanity).  
- Runs a basic SCA flow (correlation checks or lightweight CPA/DPA) depending on which cells you execute.  
- Produces plots/metrics to decide if the dataset is suitable for key‑recovery attacks.

**Notes**
- No FPGA or scope configuration is performed; data must already exist on disk.  
- Useful as a reproducible baseline before hardware‑in‑the‑loop experiments.

---

### `src/py/attack_on_external_scope_traces.ipynb`

This notebook performs **side‑channel analysis on traces recorded with an external oscilloscope** (Rigol MSO series). It emphasizes **trace quality assessment** and a **CPA** path.

**Key utility**
- `compute_and_plot_nsr(...)`: computes Noise‑to‑Signal Ratio (NSR) across aligned traces and plots it to judge capture quality/leakage; returns average NSR (linear scale).

**Typical input**
- `data/traces_mso5074.npz` — bundled traces/metadata from the external scope.

**What it does**
- Loads the external‑scope trace bundle.  
- Computes/plots NSR to identify useful leakage windows.  
- Walks through a CPA flow on selected key bytes.  
- Visualizes correlations and ranks key hypotheses.

**Notes**
- Best used after validating the capture pipeline to confirm leakage before running full key recovery.

---

### `src/py/attack_on_CW_traces.ipynb`

This notebook uses the **ChipWhisperer analysis stack** to process a local trace set and run **CPA**. It mirrors the external‑scope flow but relies on ChipWhisperer’s analyzer utilities.

**Key utility**
- `compute_and_plot_nsr(...)`: same role—calculates NSR across aligned traces and plots the result to gauge quality/leakage.

**Typical input**
- `data/traces_1.npz` (ChipWhisperer capture, with the project file `data/traces_1/CW_305.cwp`).

**What it does**
- Initializes a CW‑style analyzer context for local datasets.  
- Assesses quality (NSR) and proceeds with CPA on selected bytes.  
- Produces correlation plots/hypothesis comparisons.

**Notes**
- Works on pre‑collected data; does not control capture hardware.  
- A good “analysis‑only” environment for ChipWhisperer workflows.

---

### `src/py/analysis.ipynb`

This notebook hosts the **core analysis classes** reusable across experiments. It provides high‑level APIs for **SNR/NSR calculation, leakage window detection, CPA/DPA attacks, plotting**, and (for AES) **key schedule helpers**.

**Main classes & capabilities**

- **`PowerAnalyzer`**
  - `calculate_snr(...)` — compute SNR (leakage strength/trace quality).  
  - `detect_leakage_window(...)` — find time ranges with strongest leakage.  
  - `cpa_attack(...)`, `dpa_attack(...)` — run single‑byte CPA/DPA attacks.  
  - `recover_full_key(...)` — orchestrate multi‑byte recovery into a full key (given appropriate intermediate model).  
  - Works with generic power‑trace datasets.

- **`SideChannelAnalyzer`** (AES‑focused)
  - `_inv_shift_rows(...)` — AES inverse ShiftRows (for round‑state modeling).  
  - `_get_power_hypothesis(...)` — compute hypothetical leakage (e.g., Hamming‑weight/distance).  
  - `run_cpa(...)`, `run_dpa(...)` — per‑byte attacks using AES intermediates (e.g., S‑Box outputs in round 1).  
  - `calculate_snr(...)` — SNR for AES intermediates.  
  - `derive_base_key_128(...)` — reverse the AES‑128 key schedule from last‑round subkeys to the original key.  
  - `plot_correlation_traces(...)`, `plot_snr(...)` — visualization helpers.

**Typical usage**
1. Load your traces/IO (e.g., `.npz` / `.npy`).  
2. Use SNR/NSR to pick a leakage window.  
3. Run `run_cpa` / `run_dpa` on target bytes; inspect correlation peaks.  
4. (AES) Combine recovered subkeys and call `derive_base_key_128` for the base key.

**Notes**
- Treat this as a small “library” of reusable analysis code: copy/import cells into other notebooks for consistency.  
- Ensure your intermediate model (e.g., S‑Box at round 1) matches the DUT algorithm.

---
