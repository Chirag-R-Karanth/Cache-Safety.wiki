<html><head></head><body>
<h2>1. Threat Model</h2>
<p>This project demonstrates <strong>Spectre v1</strong> and a <strong>Meltdown-style</strong> transient execution
attack against a <strong>custom toy RV32I speculative core</strong> built for this project (forked
from SERV/PicoRV32 and modified), running on a PYNQ board. It is an educational
demonstration, not a general-purpose exploitation tool, and it does not target any
real commercial CPU.</p>
<p><strong>In scope:</strong></p>
<ul>
<li>Spectre v1 (bounds-check bypass) via branch predictor mistraining.</li>
<li>A Meltdown-style leak via delayed privilege-check-vs-use ordering on a protected load.</li>
<li>Flush+Reload as the cache-timing covert channel for both.</li>
<li>Three hardware mitigations and their IPC/cycle cost vs. leak-success tradeoff.</li>
</ul>
<p><strong>Explicitly out of scope</strong> (and why):</p>
<ul>
<li><strong>Spectre v2 / Branch Target Injection</strong> — requires indirect branch prediction and
cross-domain BTB poisoning; our BTB is simple and not shared across privilege domains
in a way that models this cleanly.</li>
<li><strong>Spectre-RSB</strong> — requires a return stack buffer, which our core does not implement.</li>
<li><strong>MDS family (ZombieLoad, RIDL, Fallout)</strong> — these exploit microarchitectural buffers
(store buffers, fill buffers, load ports) that don't exist as distinct structures in
a 5-stage scoreboard core; faithfully modeling them needs an OoO core beyond this
project's scope.</li>
<li><strong>Real-silicon exploitation</strong> — nothing here reads host OS or other-process memory;
the "victim" and "attacker" both run as test programs on our own core in simulation
or on the FPGA.</li>
</ul>
<h2>2. Root Cause</h2>
<p>Speculative execution lets the core run instructions past an unresolved branch before
knowing whether that path is architecturally correct. If the branch turns out
mispredicted, the core squashes the instructions' <em>architectural</em> effects (register
writes, memory writes are discarded/never committed). However, <strong>microarchitectural
state is not rolled back</strong> — specifically, a speculative load still allocates a line
in the data cache. That cache line's presence or absence is externally observable
through timing, even though the value it held is never visible architecturally.</p>
<p><strong>Flush+Reload</strong>, the side channel used here: the attacker flushes a shared array from
cache, induces the victim to speculatively access <code>array[secret * 64]</code> (one cache line
per possible secret byte value), then times a reload of each of the 256 possible
offsets. The one that returns fast (cache hit) reveals the secret byte.</p>
<h2>3. Attack Walkthroughs</h2>
<h3>3.1 Spectre v1</h3>
<ol>
<li><strong>Mistrain</strong>: call the victim function repeatedly with in-bounds indices so the
2-bit BHT entry for its bounds check saturates to "taken."</li>
<li><strong>Trigger</strong>: call once with an out-of-bounds index. The core predicts taken (from
training), speculatively executes <code>load secret_array[oob_index]</code>, then uses that
byte to index a second array, pulling one specific cache line into the cache —
before the branch resolves and squashes the speculative path.</li>
<li><strong>Probe</strong>: Flush+Reload across all 256 possible offsets of the second array.</li>
<li><strong>Result</strong>: one offset returns a cache hit, recovering the secret byte.</li>
</ol>
<ul>
<li>RTL: <code>rtl/core/scoreboard.sv</code>, <code>rtl/predictor/bht_2bit.sv</code>, <code>rtl/cache/l1_dcache.sv</code></li>
<li>Testbench: <code>tb/attack/tb_spectre_v1.sv</code></li>
<li>Host code: <code>attacks/spectre_v1/</code></li>
</ul>
<h3>3.2 Meltdown-style Leak</h3>
<ol>
<li>The core has a minimal user/supervisor mode and a protected memory region readable
only in supervisor mode.</li>
<li>A user-mode load to the protected address is issued; the privilege check and the
fault are resolved <em>after</em> the load has already read the value and used it to index
a second array (ordering bug, deliberately modeled this way).</li>
<li>The architectural fault is raised and the load's result is discarded — but the
cache footprint from the dependent access remains.</li>
<li>Flush+Reload recovers the protected byte the same way as in 3.1.</li>
</ol>
<ul>
<li>RTL: <code>rtl/core/csr.sv</code> (privilege mode), <code>rtl/core/mem_stage.sv</code></li>
<li>Testbench: <code>tb/attack/tb_meltdown.sv</code></li>
<li>Host code: <code>attacks/meltdown/</code></li>
</ul>
<h2>4. Mitigations Implemented</h2>

Mitigation | Mechanism | Leak success (mitigation off → on) | IPC/cycle cost
-- | -- | -- | --
Speculation barrier (fence) | Stalls fetch past a branch until it resolves, when enabled on the relevant code path | [fill in from Phase 7 results] | [fill in]
Check-before-forward | Privilege/bounds check must complete before a dependent load's result can be used downstream | [fill in] | [fill in]
Cache-fill-on-commit | Speculative loads use a shadow buffer; the real cache is only updated when the instruction commits (invisible speculation) | [fill in] | [fill in]


<p>Each mitigation is a synthesizable RTL parameter (<code>rtl/mitigations/*.sv</code>), independently
toggleable, so the leak-success-vs-performance tradeoff can be benchmarked per
mitigation and combined. Fill in the table above from your Phase 7 measurement runs —
this table is the centerpiece of the project's analytical contribution.</p>
<h2>5. Reproducing Safely</h2>
<ul>
<li>All attacks run only against this project's own toy core, in Icarus/GTKWave
simulation or on your own PYNQ board — never against a host machine or another
process.</li>
<li>Build/run: see <code>README.md</code> for toolchain setup; <code>scripts/run_sim.sh</code> runs the full
attack + mitigation regression suite in simulation.</li>
<li>No credentials, network access, or privilege escalation on real hardware/OS is
involved anywhere in this project.</li>
</ul>
<h2>6. References</h2>
<ul>
<li>Kocher et al., <em>Spectre Attacks: Exploiting Speculative Execution</em>, 2019.</li>
<li>Lipp et al., <em>Meltdown: Reading Kernel Memory from User Space</em>, 2018.</li>
<li><a href="https://github.com/olofk/serv">SERV</a> / <a href="https://github.com/YosysHQ/picorv32">PicoRV32</a> — base core forked for this project (credit the one you actually used).</li>
<li>Yu et al., <em>Speculative Taint Tracking / Invisible Speculation</em>, for the cache-fill-on-commit mitigation design.</li>
</ul></body></html># Cache Safety & Transient Execution Attacks — Project Wiki

## 1. Threat Model

This project demonstrates **Spectre v1** and a **Meltdown-style** transient execution
attack against a **custom toy RV32I speculative core** built for this project (forked
from SERV/PicoRV32 and modified), running on a PYNQ board. It is an educational
demonstration, not a general-purpose exploitation tool, and it does not target any
real commercial CPU.

**In scope:**
- Spectre v1 (bounds-check bypass) via branch predictor mistraining.
- A Meltdown-style leak via delayed privilege-check-vs-use ordering on a protected load.
- Flush+Reload as the cache-timing covert channel for both.
- Three hardware mitigations and their IPC/cycle cost vs. leak-success tradeoff.

**Explicitly out of scope** (and why):
- **Spectre v2 / Branch Target Injection** — requires indirect branch prediction and
  cross-domain BTB poisoning; our BTB is simple and not shared across privilege domains
  in a way that models this cleanly.
- **Spectre-RSB** — requires a return stack buffer, which our core does not implement.
- **MDS family (ZombieLoad, RIDL, Fallout)** — these exploit microarchitectural buffers
  (store buffers, fill buffers, load ports) that don't exist as distinct structures in
  a 5-stage scoreboard core; faithfully modeling them needs an OoO core beyond this
  project's scope.
- **Real-silicon exploitation** — nothing here reads host OS or other-process memory;
  the "victim" and "attacker" both run as test programs on our own core in simulation
  or on the FPGA.

## 2. Root Cause

Speculative execution lets the core run instructions past an unresolved branch before
knowing whether that path is architecturally correct. If the branch turns out
mispredicted, the core squashes the instructions' *architectural* effects (register
writes, memory writes are discarded/never committed). However, **microarchitectural
state is not rolled back** — specifically, a speculative load still allocates a line
in the data cache. That cache line's presence or absence is externally observable
through timing, even though the value it held is never visible architecturally.

**Flush+Reload**, the side channel used here: the attacker flushes a shared array from
cache, induces the victim to speculatively access `array[secret * 64]` (one cache line
per possible secret byte value), then times a reload of each of the 256 possible
offsets. The one that returns fast (cache hit) reveals the secret byte.

## 3. Attack Walkthroughs

### 3.1 Spectre v1

1. **Mistrain**: call the victim function repeatedly with in-bounds indices so the
   2-bit BHT entry for its bounds check saturates to "taken."
2. **Trigger**: call once with an out-of-bounds index. The core predicts taken (from
   training), speculatively executes `load secret_array[oob_index]`, then uses that
   byte to index a second array, pulling one specific cache line into the cache —
   before the branch resolves and squashes the speculative path.
3. **Probe**: Flush+Reload across all 256 possible offsets of the second array.
4. **Result**: one offset returns a cache hit, recovering the secret byte.
- RTL: `rtl/core/scoreboard.sv`, `rtl/predictor/bht_2bit.sv`, `rtl/cache/l1_dcache.sv`
- Testbench: `tb/attack/tb_spectre_v1.sv`
- Host code: `attacks/spectre_v1/`

### 3.2 Meltdown-style Leak

1. The core has a minimal user/supervisor mode and a protected memory region readable
   only in supervisor mode.
2. A user-mode load to the protected address is issued; the privilege check and the
   fault are resolved *after* the load has already read the value and used it to index
   a second array (ordering bug, deliberately modeled this way).
3. The architectural fault is raised and the load's result is discarded — but the
   cache footprint from the dependent access remains.
4. Flush+Reload recovers the protected byte the same way as in 3.1.
- RTL: `rtl/core/csr.sv` (privilege mode), `rtl/core/mem_stage.sv`
- Testbench: `tb/attack/tb_meltdown.sv`
- Host code: `attacks/meltdown/`

## 4. Mitigations Implemented

| Mitigation | Mechanism | Leak success (mitigation off → on) | IPC/cycle cost |
|---|---|---|---|
| Speculation barrier (fence) | Stalls fetch past a branch until it resolves, when enabled on the relevant code path | [fill in from Phase 7 results] | [fill in] |
| Check-before-forward | Privilege/bounds check must complete before a dependent load's result can be used downstream | [fill in] | [fill in] |
| Cache-fill-on-commit | Speculative loads use a shadow buffer; the real cache is only updated when the instruction commits (invisible speculation) | [fill in] | [fill in] |

Each mitigation is a synthesizable RTL parameter (`rtl/mitigations/*.sv`), independently
toggleable, so the leak-success-vs-performance tradeoff can be benchmarked per
mitigation and combined. Fill in the table above from your Phase 7 measurement runs —
this table is the centerpiece of the project's analytical contribution.

## 5. Reproducing Safely

- All attacks run only against this project's own toy core, in Icarus/GTKWave
  simulation or on your own PYNQ board — never against a host machine or another
  process.
- Build/run: see `README.md` for toolchain setup; `scripts/run_sim.sh` runs the full
  attack + mitigation regression suite in simulation.
- No credentials, network access, or privilege escalation on real hardware/OS is
  involved anywhere in this project.

## 6. References

- Kocher et al., *Spectre Attacks: Exploiting Speculative Execution*, 2019.
- Lipp et al., *Meltdown: Reading Kernel Memory from User Space*, 2018.
- [[SERV](https://github.com/olofk/serv)](https://github.com/olofk/serv) / [[PicoRV32](https://github.com/YosysHQ/picorv32)](https://github.com/YosysHQ/picorv32) — base core forked for this project (credit the one you actually used).
- Yu et al., *Speculative Taint Tracking / Invisible Speculation*, for the cache-fill-on-commit mitigation design.