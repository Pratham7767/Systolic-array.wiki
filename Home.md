# Systolic-array
An 8×8 output-stationary systolic array that multiplies two signed INT8
matrices, with a scheduling FSM handling input skew and result drain.

---

## 1. Overview

| | |
|---|---|
| Operation | `C = A × B`, N×N signed INT8 in, N×N signed 32-bit out |
| Array | 8×8 = **64 MAC units** (parameterized; tested at N = 4, 8, 16) |
| Dataflow | output stationary |
| Throughput | `1 + (3N−2) + N` cycles per matrix multiply — **31 cycles for 8×8** |
| Language | Verilog |
| Verification | cocotb, 7 test groups, full-matrix comparison against a reference |
| Lint | clean under `verilator --lint-only -Wall` |

---

## 2. What "systolic" actually means

A systolic array is a mesh of identical, simple processing elements
where **data flows between neighbours only**, one hop per clock. No PE
talks to a distant PE, no PE reads from a shared memory mid-computation,
and no global broadcast exists.

That constraint buys two things:

1. **Short wires.** Every connection is nearest-neighbour, so the
   physical design does not degrade as the array grows.
2. **Flat timing.** Every PE boundary is registered, so adding PEs adds
   area and throughput but **never lengthens the critical path**. The
   scaling table in section 7 shows this measured.

The cost is that data has to arrive at exactly the right time, which is
what all the skew arithmetic below is for.

---

## 3. Output stationary, and the alternatives

Three dataflows are common. It is worth knowing all three, because "why
this one?" is a natural interview question.

| Dataflow | What stays put | Good when |
|---|---|---|
| **Output stationary** (this design) | each PE owns one element of C | accumulation is long; avoids writing partial sums out |
| Weight stationary | weights stay in the PEs, activations stream | the same weights are reused across many inputs (inference) |
| Row stationary | a row of the computation is kept local | balancing all three data types' movement |

Here PE(i,j) owns C[i][j] for the entire computation. Operands move
through it; the result never moves until drain time. The advantage is
that partial sums — the widest data in the system, 32 bits versus 8 —
never leave the PE.

The honest limitation: **weights are re-streamed on every run**. For
inference, where the same weight matrix is reused across thousands of
activations, weight-stationary would be the better choice.

---

## 4. The skew — the heart of the design

For PE(i,j) to accumulate C[i][j] = Σ a[i][k]·b[k][j], the two operands
`a[i][k]` and `b[k][j]` must arrive **in the same PE on the same cycle**,
for every k.

Because every hop costs exactly one register, this falls out of simple
arithmetic if the edges are skewed:

```
a[i][k] enters the west edge  at t = i + k   →  reaches column j at t = i + k + j
b[k][j] enters the north edge at t = j + k   →  reaches row    i at t = j + k + i
```

Both equal `i + j + k`. **Same cycle, every k.** So row i of A is delayed
by i cycles at the west edge, column j of B by j cycles at the north
edge, and the PEs themselves need no addressing logic whatsoever.

The last product lands in PE(N−1,N−1) at `t = 3N−3`, which is why
COMPUTE runs for `3N−2` cycles.

### The zero-padding trick

Outside the window `0 ≤ k < N`, the controller presents **zero** at the
edges instead of gating with a valid bit. Multiplying by zero
contributes nothing to the accumulator, so correctness is unaffected —
and this saves threading a valid signal through all 64 PEs and the
per-PE logic to act on it.

This is a small decision but a good one to be able to justify: it trades
a tiny amount of wasted switching activity for a meaningful reduction in
control complexity. (If power mattered more than area, gating would win
instead.)

---

## 5. Controller FSM

| State | Cycles | What happens |
|---|---|---|
| `IDLE` | — | accepts matrix loads through the host port, waits for `start` |
| `CLEAR` | 1 | zeroes every accumulator |
| `COMPUTE` | 3N−2 | skewed operand feed into the west and north edges |
| `DRAIN` | N | accumulators shift downwards; one row of C leaves per cycle |

`CLEAR` exists for a specific reason: without it, the second matrix
multiply would accumulate on top of the first one's results.
`test_back_to_back_runs` is the test that would catch its absence.

**Drain order:** the bottom row of the array holds row N−1 of C, so
results emerge **bottom row first**. The `result_row` output says which
row of C each cycle carries, so the consumer does not have to track it.

---

## 6. Module map

| File | Role |
|---|---|
| `rtl/pe.v` | one MAC: multiply, accumulate, pass-through registers, drain shift |
| `rtl/pe_array.v` | the N×N mesh — pure structure, two nested generate loops |
| `rtl/systolic_array.v` | operand storage, host load port, FSM, skew logic, result registration |
| `syn/scaling.sh` | Yosys sweep across array sizes |

The split matters: **`pe.v` holds no control state at all**. Everything
about scheduling lives in the top level. That is what allows the mesh to
be 20 lines of generate loops, and it is why changing N is a parameter
change rather than a redesign.

### Inside a PE

Three mutually exclusive behaviours:

- `clear` — zero the accumulator
- `drain` — act as one stage of a vertical shift register
- `en` — accumulate `a_in × b_in`

Plus, unconditionally, register `a_in → a_out` (east) and `b_in → b_out`
(south). Those registers are what make the skew arithmetic in section 4
true.

---

## 7. Measured scaling

From `syn/scaling.sh` (Yosys, technology-independent mapping, flattened):

| N | PEs | cells | registers | cells / PE | logic levels |
|---|---|---|---|---|---|
| 2 | 4 | 3,654 | 244 | 913 | **67** |
| 4 | 16 | 13,389 | 853 | 836 | **67** |
| 8 | 64 | 51,743 | 3,222 | 808 | **67** |

Two things to read out of this:

1. **Logic levels are constant at 67** from 4 PEs to 64. This is the
   systolic property, measured rather than claimed: because every PE
   boundary is registered and all wiring is nearest-neighbour, growing
   the array does not lengthen the critical path. Throughput scales with
   area; clock frequency does not degrade.
2. **Cells per PE falls slightly** (913 → 808) as N grows, because the
   fixed controller cost is amortised over more PEs.

Caveat, same as the companion `int8-mac` project: logic levels is a
proxy for the critical path, not a timing number. Real ns figures need
STA against a liberty file.

---

## 8. Verification

Every test loads A and B through the host port, runs the array, collects
the drained rows, and compares **the entire result matrix** against a
plain Python matmul. Nothing is checked against the RTL's own internals,
so a scheduling mistake surfaces as a wrong matrix rather than passing
quietly.

| Test | What it proves |
|---|---|
| `test_identity` | A × I returns A — the most readable possible check on skew and drain order |
| `test_known_small_values` | all-ones × all-ones gives N everywhere |
| `test_random_matrices` | 8 random signed INT8 matrix pairs |
| `test_extreme_values` | all −128: worst case for accumulator growth (N·128·128 must fit in 32 bits) |
| `test_back_to_back_runs` | the second run is not polluted by the first |
| `test_zero_matrix` | multiplying by zero clears previous contents |
| `test_busy_and_done` | `busy` covers the whole run, `done` pulses at the end |

Run at three array sizes:

```bash
cd tb && make all-sizes     # N = 4, 8, 16
```

Testing at multiple N is the point of a parameterized design — it proves
the parameterization is real rather than decorative. Several classes of
bug (off-by-one in skew, wrong drain count, index-width truncation) only
show up when N changes.

---

## 9. Bugs found while building this

1. **Drain was off by one.** `result_valid` was registered but
   `result_data` came straight off the array. The same clock edge that
   raised valid also shifted the next row into the bottom of the array,
   so the data was already stale when the consumer looked at it.
   Symptom: row 0 of every result came out as zeros. Fix: register the
   data on the same edge as the valid.

2. **Five genuine width mismatches**, flagged by Verilator: a 16-bit
   counter compared against and subtracted from 32-bit integer loop
   indices, and a result-row calculation producing more bits than the
   port could hold. These were fixed by sizing the intermediates
   properly rather than by suppressing the warnings — which also changed
   the synthesis numbers slightly, hence the tables being regenerated.

Point 2 is worth remembering as a habit: lint warnings about width are
rarely noise in RTL. Verilog's implicit width rules will silently
truncate or extend, and the simulator will happily agree with you.

---

## 10. Known limitations

- **Weights reload every run** (see section 3).
- **No double buffering.** The array is idle during load and drain; a
  second accumulator bank would let the next matmul start while the
  previous result drains.
- **No tiling.** Matrices larger than N×N need to be blocked, with
  partial sums accumulated across passes — that is a controller and
  memory problem, not an array problem.
- **The PE uses a plain `*` operator**, so the multiplier is whatever the
  synthesiser infers.
- Host load port writes one element per cycle, so loading two 8×8
  matrices takes 128 cycles — four times longer than the multiply itself.

---

## 11. Possible next steps

- **Drop in the Booth/Wallace datapath** from the companion `int8-mac`
  project so PE area and timing are controlled rather than inferred.
- **Weight-stationary mode**, keeping B resident across many activation
  streams.
- **Double-buffered accumulators** to overlap drain with the next
  compute.
- **Tiling controller** for matrices larger than the array.
- Wide load port or DMA so operand loading stops dominating the cycle
  count.
