# Computer Architecture (15 MCQs)

← [Chapter 08 notes](README.md) · **Aim for ≤ 70 s per question.** Each wrong answer costs ¼ of the question's marks. Skip a question unless you can eliminate at least two options.

All numeric answers were checked with Python, including a brute-force truth table for the K-map question.

---

### Q1. What is (2AF)₁₆ in octal?
(a) 1257 (b) 1527 (c) 2517 (d) 687 (e) 1275

<details><summary>Solution</summary>

**Answer: (a)**
1. Convert to binary: 2AF = 0010 1010 1111.
2. Regroup into 3-bit groups from the right: 001 010 101 111.
3. Read each group as an octal digit: 1 2 5 7.

As a check, 1×512 + 2×64 + 5×8 + 7 = 687 in decimal. Option (d) is that decimal value, not the octal number.
**Concept:** To convert hex to octal, go through binary: 4-bit groups become 3-bit groups.
</details>

### Q2. What is −45 as an 8-bit two's-complement number, in hexadecimal?
(a) 0xD2 (b) 0xAD (c) 0xD3 (d) 0x2D (e) 0xB3

<details><summary>Solution</summary>

**Answer: (c)**
1. +45 = 0010 1101.
2. Invert the bits: 1101 0010 = 0xD2. This is the one's complement, which is option (a).
3. Add 1: 1101 0011 = 0xD3.

Option (b), 1010 1101, is the sign-magnitude form.
**Concept:** An n-bit two's-complement number ranges from −2ⁿ⁻¹ to 2ⁿ⁻¹ − 1, so 8 bits give −128 to 127. There is only one zero.
</details>

### Q3. What is the minimal sum-of-products form of F(A, B, C) = Σm(0, 2, 4, 5, 6)?
(a) A′ + C′ (b) C′ + AB′ (c) AC′ + B′ (d) A′C′ + AB′ (e) C′ + AB

<details><summary>Solution</summary>

**Answer: (b)**
- The minterms 0, 2, 4 and 6 all have C = 0. They form a quad that wraps around the K-map, giving **C′**.
- Minterms 4 (100) and 5 (101) form a pair, giving **AB′**.

So F = C′ + AB′. Option (d) misses minterm 6 (110). Option (c) wrongly includes minterm 1.
**Concept:** On a K-map, group cells in powers of two, make each group as large as possible, and remember that edges wrap around. Overlapping groups are allowed.
</details>

### Q4. A JK flip-flop starts with Q = 0. These (J, K) inputs are applied at four successive clock edges: (1, 0), (1, 1), (0, 0), (1, 1). What is the sequence of Q after each edge?
(a) 1 1 1 0 (b) 1 0 1 0 (c) 0 1 1 0 (d) 1 0 0 1 (e) 1 1 0 1

<details><summary>Solution</summary>

**Answer: (d)**
The JK behaviour is: 10 = set, 11 = toggle, 00 = hold, 01 = reset.

| Edge | (J, K) | Action | Q |
|---|---|---|---|
| Start | — | — | 0 |
| 1 | (1, 0) | Set | 1 |
| 2 | (1, 1) | Toggle | 0 |
| 3 | (0, 0) | Hold | 0 |
| 4 | (1, 1) | Toggle | 1 |

Option (b) treats (0, 0) as a toggle.
**Concept:** Q⁺ = JQ′ + K′Q. A T flip-flop is a JK flip-flop with J = K = T. In a level-triggered JK flip-flop with J = K = 1, the race-around condition can occur. Master–slave or edge-triggered designs avoid it.
</details>

### Q5. Memory contains M[500] = 800, M[800] = 1200 and M[1200] = 50. The instruction `LOAD R1, @500` uses indirect addressing. What value ends up in R1?
(a) 500 (b) 800 (c) 50 (d) 1300 (e) 1200

<details><summary>Solution</summary>

**Answer: (e)**
With indirect addressing, the address field (500) points to the location that holds the effective address. So EA = M[500] = 800, and the operand is M[800] = 1200.

The other common modes give these results:
- Immediate addressing gives 500.
- Direct addressing gives M[500] = 800, which is option (b).
- Double indirection would give 50, which is option (c).

**Concept:** Addressing modes:

| Mode | Operand |
|---|---|
| Immediate | The operand is in the instruction. |
| Direct | EA = A. |
| Indirect | EA = M[A]. |
| Register indirect | EA = R. |
| Indexed / base | EA = A + R. |
| PC-relative | EA = PC + offset. |
</details>

### Q6. A processor uses fixed 32-bit instructions and has 50 distinct operations. Each instruction names two registers from a file of 32 general-purpose registers, and the remaining bits form an immediate field. How wide is the immediate field?
(a) 16 bits (b) 15 bits (c) 20 bits (d) 14 bits (e) 10 bits

<details><summary>Solution</summary>

**Answer: (a)**
- Opcode: ⌈log₂ 50⌉ = 6 bits.
- Each register operand: log₂ 32 = 5 bits, so two operands need 10 bits.
- Immediate field: 32 − 6 − 10 = 16 bits.

Option (b) wrongly uses 7 opcode bits.
**Concept:** Field width = ⌈log₂(number of choices)⌉. A 16-bit signed immediate ranges from −32768 to 32767.
</details>

### Q7. An ideal 5-stage pipeline with equal stage delays and no stalls executes 100 instructions. What is its speedup over a non-pipelined processor?
(a) 5.00 (b) 4.81 (c) 4.95 (d) 0.21 (e) 104

<details><summary>Solution</summary>

**Answer: (b)**
- The pipeline needs k + n − 1 = 104 cycles.
- The non-pipelined processor needs n × k = 500 cycles.
- Speedup S = nk / (k + n − 1) = 500 / 104 ≈ 4.81.

Option (a), 5.00, is the limit as n approaches ∞. Option (e) is the cycle count, not the speedup.
**Concept:** Maximum speedup equals the number of stages k. Efficiency = S/k and throughput = n / ((k + n − 1)·τ).
</details>

### Q8. A 4-stage pipeline has stage delays of 150, 120, 160 and 140 ps, and each pipeline latch adds 10 ps. What are the clock cycle time and the approximate speedup over the non-pipelined design for a very large number of instructions?
(a) 160 ps, 3.56 (b) 150 ps, 3.80 (c) 170 ps, 3.35 (d) 142.5 ps, 4.00 (e) 170 ps, 4.00

<details><summary>Solution</summary>

**Answer: (c)**
- Clock cycle time = slowest stage + latch delay = 160 + 10 = 170 ps.
- The non-pipelined design takes the sum of all stage delays: 570 ps per instruction.
- For large n, speedup ≈ 570 / 170 ≈ 3.35.

Option (a) ignores the latch delay, and option (e) assumes the ideal speedup of k.
**Concept:** The bottleneck stage sets the clock. Unbalanced stages and latch overhead both reduce the speedup below k.
</details>

### Q9. Consider this instruction sequence:

```
ADD R1, R2, R3   ; R1 ← R2 + R3
SUB R4, R1, R5   ; R4 ← R1 − R5
```
What hazard does it create, and what is the usual hardware fix?
(a) WAR; register renaming (b) WAW; register renaming (c) Structural; duplicate the ALU (d) Control; branch prediction (e) RAW (true data dependence); operand forwarding (bypassing)

<details><summary>Solution</summary>

**Answer: (e)**
`SUB` reads R1 before `ADD` has written it back, which is a read-after-write (RAW) hazard. Forwarding sends the ALU result straight to the next instruction's input. Stalls are needed only in some cases, such as a load-use hazard.

WAR and WAW (options a and b) are name dependences. They matter mainly in out-of-order pipelines and are removed by register renaming.
**Concept:** Pipeline hazards are of three kinds:
- Structural: a resource conflict.
- Data: RAW, WAR or WAW.
- Control: caused by branches.
</details>

### Q10. A cache has an access time of 10 ns, main memory has an access time of 100 ns, and the hit ratio is 0.9. The cache is checked first, and main memory is accessed only after a miss is detected (hierarchical access). What is the average memory access time?
(a) 19 ns (b) 11 ns (c) 110 ns (d) 28 ns (e) 20 ns

<details><summary>Solution</summary>

**Answer: (e)**
- Hit: 10 ns. Miss: 10 + 100 ns.
- Tavg = 0.9 × 10 + 0.1 × (10 + 100) = 9 + 11 = 20 ns.
- Equivalently, Tavg = 10 + 0.1 × 100 = 20 ns.

Option (a), 19 ns, applies to **simultaneous** access, where the miss time is only 100 ns.
**Concept:**
- Hierarchical: Tavg = Tc + (1 − h)·Tm.
- Simultaneous: Tavg = h·Tc + (1 − h)·Tm.
</details>

### Q11. A direct-mapped cache is 32 KB with 64-byte blocks, and the processor uses 32-bit byte addresses. How many tag, index and offset bits does an address have?
(a) 17, 9, 6 (b) 16, 10, 6 (c) 19, 7, 6 (d) 20, 9, 3 (e) 17, 6, 9

<details><summary>Solution</summary>

**Answer: (a)**
- Offset = log₂ 64 = 6 bits.
- Number of lines = 32 KB / 64 B = 512, so the index needs 9 bits.
- Tag = 32 − 9 − 6 = 17 bits.

Option (c) gives the split for a 4-way set-associative cache of the same size: 128 sets, so a 7-bit index and a 19-bit tag.
**Concept:** Increasing associativity shrinks the index by log₂(ways) bits and grows the tag by the same amount. A fully associative cache has no index.
</details>

### Q12. A 2-way set-associative cache has 16 lines in total. To which set does main-memory block 45 map?
(a) 13 (b) 1 (c) 5 (d) 6 (e) 22

<details><summary>Solution</summary>

**Answer: (c)**
- Number of sets = 16 / 2 = 8.
- Set = block number mod number of sets = 45 mod 8 = 5.

Option (a), 45 mod 16 = 13, is the line the block would use in a **direct-mapped** cache with 16 lines.
**Concept:** Direct-mapped: line = block mod lines. k-way set-associative: set = block mod (lines / k). The block can then go into any of the k ways in that set.
</details>

### Q13. A program runs `for (i = 0; i < n; i++) sum += a[i];` over a large array. Which statement best explains why caching helps this program?
(a) Only temporal locality applies. (b) Only spatial locality applies. (c) Neither kind of locality applies, because each element is used once. (d) Consecutive `a[i]` elements share cache blocks (spatial locality), while `sum`, `i` and the loop's instructions are reused repeatedly (temporal locality). (e) Cache helps mainly because it is non-volatile.

<details><summary>Solution</summary>

**Answer: (d)**
Each `a[i]` is read only once, but its neighbours arrive in the same cache block, so the following reads hit. The loop body and its variables are touched on every iteration. Option (c) overlooks spatial locality. Option (e) is false because cache is SRAM, which is volatile.
**Concept:** The memory hierarchy, from fast, small and costly to slow, large and cheap: registers → L1 → L2 → L3 → main memory (DRAM) → SSD/HDD → tape. The hierarchy works because programs show locality of reference.
</details>

### Q14. In which DMA transfer mode does the DMA controller take the system bus for one word at a time and then hand it back to the CPU?
(a) Burst (block) mode (b) Cycle-stealing mode (c) Programmed I/O (d) Polling (e) Daisy chaining

<details><summary>Solution</summary>

**Answer: (b)**
In cycle-stealing mode, the controller takes the bus for one word at a time, so the CPU is slowed only slightly. Burst mode (a) holds the bus until the whole block has been transferred. A third mode, transparent DMA, uses the bus only when the CPU is not using it. Programmed I/O and polling (c and d) keep the CPU busy throughout the transfer. Daisy chaining (e) is a method for setting interrupt or bus priority.
**Concept:** DMA bus handshake: DMA request → HOLD → HLDA (hold acknowledge) → transfer → interrupt to the CPU on completion. With vectored interrupts, the device supplies the address of its ISR.
</details>

### Q15. Which of these is NOT a typical characteristic of a RISC processor?
(a) Fixed-length instructions (b) A load/store architecture, where only loads and stores access memory (c) A large general-purpose register file (d) Many complex addressing modes and a microprogrammed control unit (e) Most instructions complete in one cycle, with heavy use of pipelining

<details><summary>Solution</summary>

**Answer: (d)**
Many complex addressing modes, variable-length instructions, memory-to-memory operations and microprogrammed control are CISC traits, as in x86. RISC designs such as ARM, RISC-V and MIPS favour few, simple modes and hardwired control.
**Concept:**
- RISC: simple instructions, more of them per program, easy pipelining, and the compiler does more work.
- CISC: rich instructions, denser code, and the hardware does more work.
</details>

---

## Answer key

| Q | Ans | Q | Ans | Q | Ans |
|---|---|---|---|---|---|
| 1 | a | 6 | a | 11 | a |
| 2 | c | 7 | b | 12 | c |
| 3 | b | 8 | c | 13 | d |
| 4 | d | 9 | e | 14 | b |
| 5 | e | 10 | e | 15 | d |
