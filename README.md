# JFLAP Simulations — Theory of Computation (CCA-2)

This folder contains JFLAP 7.1 automata for two CCA-2 problems:

1. **Balanced Parentheses / Brackets** — a pushdown automaton (PDA)
2. **Ceiling Fan Speed Regulator** — a finite-state controller (FSM), provided
   as both a DFA and a Moore machine

Every `.jff` file opens directly in JFLAP. The `.png` files are JFLAP editor
screenshots. This README contains the complete design details, transition
tables, run instructions, test cases, traces, real-world interpretation, and
limitations for both simulations.

---

## Contents

- [1. File inventory](#1-file-inventory)
- [2. Quick start in JFLAP](#2-quick-start-in-jflap)
- [3. Balanced Parentheses PDA](#3-balanced-parentheses-pda)
- [4. Ceiling Fan Speed Regulator FSM](#4-ceiling-fan-speed-regulator-fsm)
- [5. Verification summary](#5-verification-summary)
- [6. Notes, limitations, and rubric map](#6-notes-limitations-and-rubric-map)

---

## 1. File inventory

| File | Type | Description |
|------|------|-------------|
| `balanced-brackets.jff` | JFLAP PDA | Main simulation: balanced `()`, `[]`, `{}` (2 states, 16 transitions) |
| `balanced-parentheses-basic.jff` | JFLAP PDA | Minimal round-parentheses-only PDA (2 states, 4 transitions) |
| `balanced-brackets-diagram.png` | Screenshot | JFLAP editor view of the main PDA |
| `ceiling-fan-fsm.jff` | JFLAP DFA | Four-speed fan DFA; one input `t`; all four states final for JFLAP |
| `ceiling-fan-moore.jff` | JFLAP Moore machine | Four-speed fan transducer; outputs `0`–`3`; no final states |
| `ceiling-fan-fsm-diagram.png` | Screenshot | JFLAP editor view of the DFA |
| `ceiling-fan-moore-diagram.png` | Screenshot | JFLAP editor view of the Moore machine |
| `README.md` | Documentation | This unified document |

### At a glance

| Problem | Automaton | Alphabet | States | Transitions | Final states | Main file |
|---------|-----------|----------|--------|-------------|--------------|-----------|
| Balanced brackets | PDA | `( ) [ ] { }` | 2 | 16 | `q1` | `balanced-brackets.jff` |
| Balanced `()` only | PDA | `( )` | 2 | 4 | `q1` | `balanced-parentheses-basic.jff` |
| Ceiling fan (DFA) | DFA | `t` | 4 | 4 | all 4 (JFLAP convention) | `ceiling-fan-fsm.jff` |
| Ceiling fan (Moore) | Moore | `t` | 4 | 4 | none (transducer) | `ceiling-fan-moore.jff` |

---

## 2. Quick start in JFLAP

1. Launch JFLAP:
   ```bash
   jflap
   # or: java -jar JFLAP.jar
   ```
2. Open a file: **File → Open**, then select any `.jff` file.
3. Simulate a string: **Input → Input String…**, type the string, then use:
   * **Step** — one transition at a time
   * **Step with Closure** — include ε-transitions (PDA)
   * **Complete** — explore all possible runs
   * **Reset** — restart the run
4. Test several strings: **Test → Multiple Run**, paste one string per line,
   then click **Run Inputs**.
5. When JFLAP asks how a PDA should accept, choose **Accept by Final State** for
   both PDA files in this folder.
6. You can drag states in the editor to rearrange the diagram and save with
   **File → Save**.

> The `.jff` files are plain XML, so they can be opened, copied, and submitted
> directly. They were created for JFLAP 7.1.

---

## 3. Balanced Parentheses PDA

### 3.1 Problem and idea

Design a PDA that accepts strings of properly balanced `()`, `[]`, and `{}`.
The stack remembers which brackets are open and in what order. Opening a
bracket pushes it; a closing bracket is allowed only if it matches the current
top of the stack, which is then popped. At the end of the input, the stack must
contain only the bottom marker `Z`.

This LIFO behaviour is exactly what is needed for nested delimiters:
`{[()]}` is accepted, while `([)]` is rejected because the `)` tries to close
`(` while `[` is on top.

### 3.2 Files

| File | Purpose |
|------|---------|
| `balanced-brackets.jff` | Main PDA for `()`, `[]`, `{}` |
| `balanced-parentheses-basic.jff` | Minimal PDA for `()` only |
| `balanced-brackets-diagram.png` | JFLAP screenshot of the main PDA |

![Balanced brackets PDA](balanced-brackets-diagram.png)

### 3.3 Formal definition (main PDA)

```
M = (Q, Σ, Γ, δ, q0, Z, F)

Q  = { q0, q1 }                    q0 = start state, q1 = final state
Σ  = { (, ), [, ], {, } }          input alphabet
Γ  = { Z, (, [, { }                stack alphabet; Z is the bottom marker
F  = { q1 }                        accepting state
```

The automaton starts in `q0` with `Z` as the initial stack symbol.

### 3.4 Stack convention in JFLAP

In JFLAP, the **leftmost character of a push string becomes the new top of the
stack**. For example:

* push `(Z` means `(` on top of `Z`
* push `([` means `(` on top of `[`

The stack is displayed with the top on the left.

### 3.5 Transition table (main PDA)

| # | State | Input | Stack top | Pop | Push | Next |
|---|-------|-------|-----------|-----|------|------|
| 1 | q0 | `(` | `Z` | `Z` | `(Z` | q0 |
| 2 | q0 | `(` | `(` | `(` | `((` | q0 |
| 3 | q0 | `(` | `[` | `[` | `([` | q0 |
| 4 | q0 | `(` | `{` | `{` | `({` | q0 |
| 5 | q0 | `[` | `Z` | `Z` | `[Z` | q0 |
| 6 | q0 | `[` | `(` | `(` | `[(` | q0 |
| 7 | q0 | `[` | `[` | `[` | `[[` | q0 |
| 8 | q0 | `[` | `{` | `{` | `[{` | q0 |
| 9 | q0 | `{` | `Z` | `Z` | `{Z` | q0 |
| 10 | q0 | `{` | `(` | `(` | `{(` | q0 |
| 11 | q0 | `{` | `[` | `[` | `{[` | q0 |
| 12 | q0 | `{` | `{` | `{` | `{{` | q0 |
| 13 | q0 | `)` | `(` | `(` | ε | q0 |
| 14 | q0 | `]` | `[` | `[` | ε | q0 |
| 15 | q0 | `}` | `{` | `{` | ε | q0 |
| 16 | q0 | ε | `Z` | `Z` | `Z` | q1 |

Transition 16 is the accepting ε-move: it is possible only when the input is
finished and the only stack symbol left is `Z`.

### 3.6 Basic version — round parentheses only

`balanced-parentheses-basic.jff` is the same construction restricted to `(`
and `)`:

| # | State | Input | Stack top | Pop | Push | Next |
|---|-------|-------|-----------|-----|------|------|
| 1 | q0 | `(` | `Z` | `Z` | `(Z` | q0 |
| 2 | q0 | `(` | `(` | `(` | `((` | q0 |
| 3 | q0 | `)` | `(` | `(` | ε | q0 |
| 4 | q0 | ε | `Z` | `Z` | `Z` | q1 |

This smaller file is useful as a first example before moving to three bracket
types.

### 3.7 Reading the editor diagram

JFLAP 7.1 draws every self-loop on `q0` in the same position. As a result, the
16 transition labels of the main PDA appear as a vertical list above `q0`. All
transitions are still present and work independently during simulation; the
transition tables above are the clearest way to read them.

### 3.8 Running the PDA in JFLAP

1. **File → Open** → `balanced-brackets.jff`.
2. **Input → Input String…**, enter a string such as `{[()]}`.
3. Choose **Accept by Final State** when prompted.
4. Use **Step**, **Step with Closure**, or **Complete** and watch the stack
   panel. Accepted runs end in `q1` with only `Z` on the stack.
5. For a batch test, use **Test → Multiple Run**.

### 3.9 Test cases

#### Accepted

| String | Why it is balanced |
|--------|--------------------|
| *(empty)* | Nothing is open at the end |
| `()` | One round pair |
| `[]` | One square pair |
| `{}` | One curly pair |
| `(())` | Properly nested round pair |
| `{[()]}` | Three types nested in order |
| `({[]})` | Three types nested in order |
| `()[]{}` | Sequential blocks |
| `[{()}]` | Mixed nesting and sequence |
| `{[()()]}` | Nested with siblings |
| `(()){}[]` | Nested block followed by more blocks |

#### Rejected

| String | Why it is rejected |
|--------|--------------------|
| `(` | Never closed |
| `)` | Closes nothing |
| `([)]` | Crossed pairs — `)` does not match top `[` |
| `{(})` | `}` does not match top `(` |
| `[(])` | Wrong closing order |
| `((]))` | Extra closer / mismatch |
| `{)` | Missing `}` and mismatched `)` |
| `][` | Starts with a closer |

#### Example trace — `{[()]}` (accepted)

Stack is written **top on the left**.

| Step | Input read | Stack | Reason |
|------|------------|-------|--------|
| 0 | — | `Z` | Start |
| 1 | `{` | `{ Z` | Push `{` |
| 2 | `[` | `[ { Z` | Push `[` |
| 3 | `(` | `( [ { Z` | Push `(` |
| 4 | `)` | `[ { Z` | `)` matches top `(` → pop |
| 5 | `]` | `{ Z` | `]` matches top `[` → pop |
| 6 | `}` | `Z` | `}` matches top `{` → pop |
| 7 | ε | `Z` | Input empty, top `Z` → q1 (accept) |

#### Example trace — `([)]` (rejected)

| Step | Input read | Stack | Reason |
|------|------------|-------|--------|
| 0 | — | `Z` | Start |
| 1 | `(` | `( Z` | Push `(` |
| 2 | `[` | `[ ( Z` | Push `[` |
| 3 | `)` | `[ ( Z` | Top is `[`, not `(` → no transition |

The input is not fully consumed and `q1` is never reached, so the string is
rejected.

### 3.10 Real-world interpretation

The same stack discipline is used by compilers, interpreters, JSON/XML
parsers, and code editors to check delimiters and highlight matching brackets.
The PDA models the essential rule: the most recently opened bracket must be the
first one closed.

### 3.11 Limitations

* A single stack handles one level of nesting but not long-distance
  dependencies that need more than a stack (e.g. `aⁿbⁿcⁿ`).
* It validates only bracket structure, not the meaning of the text between
  brackets.
* For HTML/XML tags, whole tag names must be matched, so the alphabet would
  need to use tags as symbols rather than single characters.
* Error reporting is limited to accept/reject; locating the exact first error
  requires extra bookkeeping.

---

## 4. Ceiling Fan Speed Regulator FSM

### 4.1 Problem and modeling note

A four-speed ceiling fan is controlled by one knob. Each knob step advances the
fan to the next speed, and the sequence wraps around:

```
OFF  →  LOW  →  MEDIUM  →  HIGH  →  OFF  →  ...
```

This is a **controller/system model**, not a parser. It runs continuously and
has no meaningful concept of accepting or rejecting an input word: every state
is a valid operating speed, and every knob pulse causes exactly one transition.

### 4.2 Files and which one to use

| File | Model | Use it when |
|------|-------|-------------|
| `ceiling-fan-moore.jff` | Moore machine | **Recommended** — this is a true transducer: no final states, and each state emits its speed (`0`–`3`) |
| `ceiling-fan-fsm.jff` | DFA | Use if the assignment explicitly asks for a DFA file |
| `ceiling-fan-moore-diagram.png` | Screenshot | Moore-machine editor view |
| `ceiling-fan-fsm-diagram.png` | Screenshot | DFA editor view |

![Ceiling fan Moore machine](ceiling-fan-moore-diagram.png)

![Ceiling fan DFA](ceiling-fan-fsm-diagram.png)

### 4.3 Why the DFA version marks every state final

JFLAP’s DFA simulator is built around language acceptors: at the end of an
input it reports “accept” only if the run finishes in a final state. A fan
controller has no accepting/rejecting states, so marking only one state final
would make JFLAP report perfectly valid speeds (LOW, MEDIUM, HIGH) as failures.
For that reason `ceiling-fan-fsm.jff` marks **all four states final**.

That marking is only a JFLAP UI convention. Formally it gives `F = Q`, so the
DFA accepts `{t}*`; the accepted language is not the point of the model. The
transition cycle is the specification.

The Moore-machine file avoids the issue entirely: it has **zero final states**.
Each state has an output (`OFF = 0`, `LOW = 1`, `MEDIUM = 2`, `HIGH = 3`), and
JFLAP’s Moore simulator reports the output sequence instead of an accept/reject
verdict. That matches how a fan regulator actually behaves.

### 4.4 Formal definitions

```
DFA:    M = (Q, Σ, δ, q0, F)
Moore:  M = (Q, Σ, δ, q0, λ)

Q  = { OFF, LOW, MEDIUM, HIGH }      four fan speeds
Σ  = { t }                          one knob step (turn)
q0 = OFF                            initial state (fan starts off)
```

* **DFA version:** `F = Q` (all states final, for JFLAP only).
* **Moore version:** output function `λ(OFF)=0`, `λ(LOW)=1`,
  `λ(MEDIUM)=2`, `λ(HIGH)=3`; no final states.

### 4.5 Transition table (both files)

| Current state | Input | Next state | Speed level |
|---------------|-------|------------|-------------|
| OFF | `t` | LOW | 0 → 1 |
| LOW | `t` | MEDIUM | 1 → 2 |
| MEDIUM | `t` | HIGH | 2 → 3 |
| HIGH | `t` | OFF | 3 → 0 (wraps around) |

Each state has exactly one transition for the only input symbol, so the
automaton is deterministic and every knob step is defined.

### 4.6 State meaning and outputs

| State | Meaning | Speed level / Moore output |
|-------|---------|----------------------------|
| OFF | fan stopped | 0 |
| LOW | low speed | 1 |
| MEDIUM | medium speed | 2 |
| HIGH | high speed | 3 |

### 4.7 Running the simulations

#### Moore machine (recommended for the system view)

1. **File → Open** → `ceiling-fan-moore.jff`.
2. **Input → Input String…**, enter a sequence such as `ttt`.
3. Use **Step** or **Complete**. JFLAP shows the state and its output after
   each pulse: `0 → 1 → 2 → 3`. There is no accept/reject result.
4. The yellow boxes next to the states in the editor show the outputs
   (`0`, `1`, `2`, `3`).

#### DFA version

1. **File → Open** → `ceiling-fan-fsm.jff`.
2. **Input → Input String…**, enter a sequence such as `ttt`.
3. Use **Step** or **Complete**; every valid sequence ends in a
   double-circled state because all speeds are valid.
4. **Test → Multiple Run** can check several sequences at once.

> A symbol outside the alphabet, such as `x`, has no transition. That is not
> the fan “rejecting” the word — the input is simply outside the model’s
> domain. A real controller would ignore that pulse or flag it as a fault.

### 4.8 State traces and test cases

These are the meaningful tests for the controller: after *n* knob steps the fan
must be in the expected speed.

| Knob steps | Input | State reached | Output / speed |
|------------|-------|---------------|----------------|
| 0 | *(empty)* | OFF | 0 |
| 1 | `t` | LOW | 1 |
| 2 | `tt` | MEDIUM | 2 |
| 3 | `ttt` | HIGH | 3 |
| 4 | `tttt` | OFF | 0 |
| 5 | `ttttt` | LOW | 1 |
| 6 | `tttttt` | MEDIUM | 2 |
| 7 | `ttttttt` | HIGH | 3 |
| 8 | `tttttttt` | OFF | 0 |

#### Example trace — four turns

| Step | Input read | State after step | Output |
|------|------------|------------------|--------|
| 0 | — | OFF (initial) | 0 |
| 1 | `t` | LOW | 1 |
| 2 | `t` | MEDIUM | 2 |
| 3 | `t` | HIGH | 3 |
| 4 | `t` | OFF (wraps around) | 0 |

### 4.9 Real-world interpretation

The FSM models the control logic of a rotary ceiling-fan switch or a
microcontroller-based regulator:

* The **state** is the current speed setting; the fan is always in exactly one
  speed.
* The **single input** `t` represents one detent or pulse of the knob.
* The **cycle** gives the expected wrap-around after the highest speed, so the
  fan never gets stuck and needs no separate reset.
* The **Moore output** is the speed level sent to the motor/relay driver.
* In firmware this is a `switch`/state-machine routine: read a knob pulse, move
  to the next speed, and drive the outputs for that speed.

### 4.10 Limitations

* The knob is modeled in one direction only; reverse (counter-clockwise)
  rotation is not represented.
* One pulse is assumed per speed step; real rotary encoders produce
  Gray-coded signals and need debouncing, which is outside the FSM.
* No idle/“no turn” symbol is included — only actual knob steps are inputs.
* Physical behaviour (motor spin-down, relay delay, power failure) is not
  modeled; the FSM captures only the logical speed sequence.
* Out-of-alphabet input is outside the model; there is no error state.

---

## 5. Verification summary

Both simulations were loaded with JFLAP’s own XML parser and simulated with
JFLAP’s automaton classes.

### Balanced brackets PDA

* `balanced-brackets.jff`: 2 states, 16 transitions.
* `balanced-parentheses-basic.jff`: 2 states, 4 transitions.
* Accepted and rejected test strings behave as listed in §3.9, including
  `{[()]}` (accept), `()[]{}` (accept), `([)]` (reject), and `(])` (reject).

### Ceiling fan FSM

* `ceiling-fan-fsm.jff`: 4 states, 4 transitions, all states final.
* `ceiling-fan-moore.jff`: 4 states, 4 transitions, 0 final states.
* The state cycle is `OFF → LOW → MEDIUM → HIGH → OFF`.
* The Moore simulator produces the output sequence `0 → 1 → 2 → 3` for `ttt`
  and wraps back to `0` after four turns.

---

## 6. Notes, limitations, and rubric map

### General notes

* All automata are deterministic in their transition structure; the PDA uses
  ε-moves only to enter the final state.
* JFLAP 7.1 stacks multiple self-loop labels on top of each other. The
  transition tables in this README are the authoritative reference.
* Screenshots were taken from JFLAP and show the actual editor diagrams.
* The `.jff` files are self-contained XML and can be submitted as-is.

### How this README maps to the CCA rubric

| Rubric criterion | Where to find it |
|------------------|------------------|
| Real-world problem understanding | §3.1, §4.1, §3.10, §4.9 |
| Alphabet / input and states | §3.3, §3.5, §4.4, §4.6 |
| Transition design | §3.5, §3.6, §4.5 |
| JFLAP implementation | `.jff` files + screenshots |
| Testing and validation | §3.9, §4.8, §5 |
| Real-world interpretation | §3.10, §4.9 |
| Limitations and analysis | §3.11, §4.10, §6 |
| Documentation and presentation | This README and the JFLAP diagrams |
