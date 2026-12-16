# NEBULA — agentic RTL timing closure

**Team PathForge · Astera Labs Nebula Challenge @ IIT Bombay · 🏆 1st place**

## The competition

The Astera Labs Nebula Challenge at IIT Bombay set the digital track this problem: use generative
AI to help a chip design meet its clock-speed target, while keeping its function unchanged.

**Why it matters:** a chip works at its target clock speed only if every signal arrives in time.
Engineers normally find the slow paths and rewrite the design by hand, over many rounds.
NEBULA automates that loop and checks every change.

**Result:** First Prize, 21 November 2026.

**Team PathForge:** Anukriti, Durga Prasad Reddi, Jaswanth Kesanam

### Award

<img src="images/first_prize_certificate.jpg" alt="Certificate of Achievement: First Prize in NEBULA@IITB, 21 November 2026" width="420">

*Certificate of Achievement for the First Prize in NEBULA@IITB, organized by Astera Labs with
IIT Bombay (one of the three team members' certificates; signatures blurred for privacy).*

![Team PathForge receiving the NEBULA award from Astera Labs](images/award_ceremony.jpg)

*Team PathForge at the award ceremony with the certificates and the INR 50,000 prize cheque from
Astera Labs. Organizing partner: EE Department and SemiX, IIT Bombay.*

## What NEBULA does

NEBULA is an LLM-agent pipeline that fixes setup-timing violations (signals arriving too late)
**by rewriting RTL**, the source code of the chip. Gate sizing is used only as a last step, for a
small remainder that RTL changes could not close. An agent proposes a change, and the change
is kept only if it passes every gate:

1. **Static timing (STA):** the targeted paths must actually get faster.
2. **Simulation:** the design still passes its testbench.
3. **Formal equivalence:** the new RTL is *proven* to behave the same as the original
   (sequential equivalence, including deliberate pipeline-latency changes).
4. **Power and area budgets:** total area and power stay inside fixed limits.

Every attempt, accepted or rejected, is recorded with its measured numbers.

## How it works (high level)

```
 synthesize + STA ─► rank violations ─► map each failing path back to RTL lines
        ▲                                         │
        │                                         ▼
 record result ◄─ power/area check ◄─ formal proof ◄─ simulation ◄─ STA gate ◄─ agent rewrites RTL
```

Twelve stages per iteration. Failing gate-level paths are traced back to the exact RTL lines
and operators that cause them, related paths are grouped so one fix serves many, and candidate
techniques are ranked before the agent writes any code. A ledger carries what worked and what
failed into the next iteration.

*The implementation is proprietary and not part of this repository.*

## Results

### Crypto co-processor (main benchmark)
AES-128/256, SHA-256, ChaCha20 and BLAKE2s engines behind a UART host; 10 clock domains;
sky130 HD, typical corner.

| | Before | After NEBULA |
|---|---|---|
| Setup violations (with 10% pre-layout margin) | 953 | **0** |
| Worst negative slack (WNS) | −11.113 ns | **0.000 ns** |
| Total negative slack (TNS) | −3108.36 ns | **0.000 ns** |
| Domains closed | 5 of 10 | **10 of 10** (9 by RTL changes alone) |
| Area | 584,253 µm² | +2.80 % |
| Power (20 µs workload) | 61.569 mW | 61.625 mW (+0.09 %) |
| Violations after place & route | 1,191 | **0** |

15 iterations: 10 accepted, 5 rejected at the STA gate. The last 0.036 ns on one domain was
closed by user-authorized, scoped gate sizing; everything else was RTL. Details:
[results/crypto_soc.md](results/crypto_soc.md).

### NEBULA vs a plain LLM (sensor-hub benchmark)
Same model, same RTL, rules, tools and iteration cap; the plain-LLM arm got no pipeline.

| | NEBULA | Plain LLM |
|---|---|---|
| Domains closed | **5 of 5** | 4 of 5 |
| Failing endpoints left | **0** | 163 |
| Power change | **+1.72 %** | +4.87 % |
| Extra latency | **+2 cycles** | +7 cycles |
| Area change | +1.30 % | **+0.44 %** |

n = 1 run per arm. Details: [results/vs_plain_llm.md](results/vs_plain_llm.md).

## Tools

Yosys · OpenSTA · OpenROAD · Icarus Verilog · SkyWater sky130 HD · Claude Code

## Credits

Third-party RTL in the crypto benchmark: Secworks Sweden AB (AES, SHA-256, ChaCha20, UART) and
Assured AB (BLAKE2s), BSD 2-clause, by Joachim Strömbergson. The SoC integration (host
controller, engine wrappers, async FIFOs, clock dividers, reset synchronizers) was written by
the team.

---
© 2026 Team PathForge. All rights reserved. This repository is a showcase; no licence to reuse
its contents is granted.
