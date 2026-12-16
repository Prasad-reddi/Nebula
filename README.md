# NEBULA: AI that fixes chip designs, with proof

**🏆 First Prize, NEBULA@IITB (Astera Labs with IIT Bombay), 21 November 2026 · Team PathForge**

**Every chip has a speed it promises to run at. NEBULA is an AI agent that finds what is slowing a
chip design down, fixes it, and proves that the chip still does the same job.**

## ▶ See it working

**[Open the demo](https://prasad-reddi.github.io/Nebula/demo/)** and press **Start run**. It opens in
any browser, with nothing to install.

[![NEBULA demo: replay of a recorded run](images/demo_preview.jpg)](https://prasad-reddi.github.io/Nebula/demo/)

It replays a real 8-hour run in about two minutes: the AI picks a slow spot, changes the design,
and the checks accept or reject each change. Watch the failure count go from 953 to 0.

## The problem, in plain words

A chip works like a factory assembly line that moves to a fixed beat. At every beat, each station
must finish its work and pass it on. If even one station is late, the next one receives wrong or
incomplete work, and the chip can give wrong answers.

Before a chip is manufactured, engineers must find every late station and redesign it. This is
called *timing closure*. It is slow, skilled work: fixing one station can delay another, so the
team repeats the cycle many times.

## Why not simply ask an AI to fix it?

An AI can suggest a faster design quickly, but it can also be confidently wrong. A mistake found
after manufacturing cannot be patched like an app; the chip may have to be made again. So the real
barrier to using AI here is **trust**.

## What we built

NEBULA is a working AI agent that runs the whole repair cycle and never takes its own word for a
fix. **The AI proposes; proof decides.**

| Step | Usual manual work | With NEBULA |
|---|---|---|
| Find the slow spots | Engineer reads long timing reports | Automatic, traced back to the exact lines of the design |
| Decide the fix | Engineer's experience | AI agent picks from ranked techniques and past attempts |
| Check it is faster | Engineer re-runs the tools | Automatic; rejected if it is not faster |
| Check nothing broke | Testing and review | Automatic testing **and** a mathematical proof |
| Check the cost | Compared by hand | Automatic limits on chip size and power |

People still set the goals and limits, and approve exceptions.

## What it achieved

| Question | Result |
|---|---|
| Did it fix the problem? | Timing failures went from **953 to 0** on a test design with four data-security engines |
| How many attempts? | 15: 10 accepted, 5 rejected by its own checks |
| What did it cost? | 2.8 % more chip area and 0.09 % more power |
| Is it better than the AI alone? | On a second design, the same AI model without NEBULA left **163 failures; NEBULA left 0** (one run each) |

Full measurements: [main test design](results/crypto_soc.md) ·
[NEBULA vs the AI alone](results/vs_plain_llm.md)

**Limits, stated openly:** these are test designs checked with open-source tools, not a
manufactured chip. One fix out of the ten was a user-approved change of gate sizes instead of an
AI redesign. We have not yet measured the engineering time saved.

## Why it matters commercially

- **Chip projects run late.** In the 2026 Siemens EDA and Wilson Research study, about
  [three out of four projects missed their original schedule](https://blogs.sw.siemens.com/verificationhorizons/2026/10/28/are-we-looking-beyond-the-numbers-in-the-2026-functional-verification-study/).
- **Companies already pay for AI in chip design.** One start-up in this field reports
  [more than 120 deployments at semiconductor companies](https://www.businesswire.com/news/home/20260729819576/en/ChipAgents-Expands-Series-A-Funding-to-$134-Million-as-Demand-Grows-for-Agentic-AI-in-Semiconductor-Design).
- **Trust is still the open question.** NEBULA is built around it: no AI change to the design
  code is kept without a test and a mathematical proof.

**Who it is for:** chip design start-ups with few timing experts, companies that sell reusable chip
blocks, and, later, large chip companies.

## Our vision: from architecture to GDSII in days, with correctness

GDSII is the final drawing file that is sent to the factory to make a chip. Going from the first
architecture to that file normally takes a team many months. Our goal is to bring it down to **a few
days, with every step checked**, so that a small team can build a chip with confidence.

| Stage | What happens | NEBULA today |
|---|---|---|
| 1. Architecture | Decide what the chip must do and its main blocks | Planned |
| 2. Design code (RTL) | Write the design | Planned |
| 3. Timing repair | Make the design fast enough, with proof | **Working: shown in the demo** |
| 4. Physical layout | Place the cells and wires on the chip | **Partly working:** runs automatically after timing repair, but not yet to factory-ready quality |
| 5. GDSII | Final checks and the file for the factory | Planned |

The same rule will apply at every stage: **the AI proposes; proof or measurement decides.**

**Next steps**
1. Run NEBULA on a real design block from a chip company.
2. Repeat the results with industry-standard commercial tools and a modern manufacturing process.
3. Measure the engineering time saved.
4. Offer a version that runs inside the customer's own network, so that their design never leaves it.

## The award

NEBULA@IITB asked teams to use generative AI to help a chip design meet its speed target while
keeping its function unchanged.

**Team PathForge:** Anukriti, Durga Prasad Reddi, Jaswanth Kesanam

### My contribution (Durga Prasad Reddi)

- **Designed the pipeline:** the sequence of steps that finds a slow spot, fixes it and checks the fix.
- **Integrated it with the AI agent,** so that the agent proposes each change and the pipeline's
  checks decide whether it is kept.
- **Refined it over repeated runs,** using what failed in one run to improve the next.

NEBULA was built as a team project with Anukriti and Jaswanth Kesanam.

<img src="images/first_prize_certificate.jpg" alt="Certificate of Achievement: First Prize in NEBULA@IITB, 21 November 2026" width="420">

*Certificate of Achievement for the First Prize in NEBULA@IITB, organized by Astera Labs with
IIT Bombay (one of the three team members' certificates; signatures blurred for privacy).*

![Team PathForge receiving the NEBULA award from Astera Labs](images/award_ceremony.jpg)

*Team PathForge at the award ceremony with the certificates and the INR 50,000 prize cheque from
Astera Labs. Organizing partner: EE Department and SemiX, IIT Bombay.*

---

## Technical details

*For readers with a chip-design background.*

NEBULA fixes setup-timing violations by rewriting RTL. Gate sizing is used only as a last step, for
a small remainder that RTL changes could not close. An agent proposes a change, and the change
is kept only if it passes every gate:

1. **Static timing (STA):** the targeted paths must actually get faster.
2. **Simulation:** the design still passes its testbench.
3. **Formal equivalence:** the new RTL is *proven* to behave the same as the original
   (sequential equivalence, including deliberate pipeline-latency changes).
4. **Power and area budgets:** total area and power stay inside fixed limits.

Every attempt, accepted or rejected, is recorded with its measured numbers.

### The loop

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

### Measured results

#### Crypto co-processor (main benchmark)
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

#### NEBULA vs a plain LLM (sensor-hub benchmark)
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
