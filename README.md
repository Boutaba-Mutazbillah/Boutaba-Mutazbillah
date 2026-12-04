# Boutaba Mu'taz billah
### Low-Level Security Researcher & Reverse Engineer (`Ring 3 ➔ Ring 0`)

```assembly
section .text
global _start

_start:
    pushfq                                  ; [0x00] Save RFLAGS state
    mov rbp, rsp                            ; [0x01] Lock stack frame
    sub rsp, 32                             ; [0x05] Allocate 32B shadow buffer

    lea rsi, [rel .code_start]              ; [0x09] Base pointer -> .code_start
    lea rdi, [rel .code_end]                ; [0x10] Bound pointer -> .code_end
    mov r15, 0xCBF29CE484222325             ; [0x17] FNV-1a 64-bit offset basis
    mov r14, 0x100000001B3                  ; [0x21] FNV-1a prime multiplier

.hash_loop:
    movzx rax, byte [rsi]
    xor r15, rax
    imul r15, r14
    inc rsi
    cmp rsi, rdi
    jne .hash_loop

    mov r13, r15
    rol r13, 17
    xor r15, r13

.code_start:
    nop
    nop
    xor rdx, rdx
    cpuid

    mov rax, 0x2061626174756F42
    xor rax, r15
    vmovq xmm0, rax

    mov rbx, 0x62207A617427754D
    xor rbx, r15
    vmovq xmm1, rbx
    vpbroadcastq ymm1, xmm1

    mov rcx, 0x00000068616C6C69
    xor rcx, r15
    vmovq xmm2, rcx
    vpbroadcastq ymm2, xmm2

    vmovq r11, xmm0
    xor r11, r15
    mov [rsp], r11

    vmovq r12, xmm1
    xor r12, r15
    mov [rsp + 8], r12

    vmovq rax, xmm2
    xor rax, r15
    mov [rsp + 16], rax

    xor rax, 0x00000068616C6C69
    lea rbx, [rel .clean_exit]
    add rbx, rax
    push rbx
    ret
.code_end:

.clean_exit:
    add rsp, 32
    popfq
    vpxor ymm0, ymm0, ymm0
    vpxor ymm1, ymm1, ymm1
    vpxor ymm2, ymm2, ymm2
    vzeroupper
    xor rax, rax
    xor rbx, rbx
    xor rcx, rcx
    xor rdx, rdx
    xor rsi, rsi
    xor rdi, rdi
    xor r8, r8
    xor r9, r9
    xor r10, r10
    xor r11, r11
    xor r12, r12
    xor r13, r13
    xor r14, r14
    xor r15, r15
    ret
```

# Hi, I'm Mu'taz billah Boutaba 

I am an **Independent Low-Level Systems & Security Researcher** based in Algeria, deeply invested in systems programming and binary security research. My primary daily environment is **Windows 10 Education**, complemented by lightweight **Arch Linux** setups for cross-platform systems exploration, working closely with bare-metal execution and software isolation mechanics.

- **Focus:** OS Internals (`Ring 3` to `Ring 0`), Reverse Engineering, and Bare-Metal Security.
- **Approach:** Speaking the CPU's native tongue—building ultra-compact, zero-API Proof-of-Concepts (PoCs) driven by pure math and raw hardware behavior.

---

## [0x01] Methodology
I do not rely on high-level APIs or automated wrappers that analysts can easily hook; my approach is built from the ground up by interacting directly with the CPU and pure mathematical logic. My research operates on a strict, self-contained **Red-vs-Blue feedback loop**:

1. **Deep Hardware Exploration:** Dissecting raw CPU instructions, registers, caches, and microarchitectural behaviors down to the cycle level—turning every newly learned instruction into both an offensive and defensive primitive.
2. **Zero-API & Math-Driven Crafting:** Writing ultra-compact, high-speed Assembly payloads driven purely by math and register manipulation—leaving zero external API calls to intercept.
3. **Self-Adversarial Testing & Documentation:** Executing custom binaries in isolated environments under debuggers (`x64dbg`, `WinDbg`) and telemetry tools to break my own logic, while rigorously mapping register and memory states with **pen and paper**.
4. **Bare-Metal Defense Engineering:** Translating discovered weaknesses into resilient, low-overhead countermeasures engineered to detect and neutralize tampering directly at the hardware level.

---

## [0x02] Core Tech Stack

```assembly
section .data
    languages:  db 'x86_64 Assembly (Zero-API / Raw CPU Primitives)', 0
    os_kernel:  db 'Windows 10 Education & Windows Internals', 0
    stack_sig:  dq 0x34365F3638782020, 0x4D53414E2F53414D, 0x30315F4E49572020

section .text
global _verify_stack

_verify_stack:
    lea r8, [rel languages]
    lea r9, [rel os_kernel]
    vmovdqu ymm0, [rel stack_sig]
    vmovdqu ymm1, [r8]
    vmovdqu ymm2, [r9]
    vpxor ymm3, ymm1, ymm2
    vpxor ymm3, ymm3, ymm0
    vmovq r15, xmm3
    vzeroupper
    ret
```

- **Languages:** `x86` / `x86_64` Assembly (NASM / MASM).
- **Toolchain & Disassemblers:** NASM, Ghidra, x96dbg (x64dbg / x32dbg), WinDbg, GoBug.
- **Editors & IDEs:** Notepad++, SASM (Simple ASM), MASM32 Editor, AkelPad.
- **Monitoring & Auditing:** Full Sysinternals Suite, Full NirSoft Tools Suite, Wireshark (Raw socket & packet telemetry), and Pen & Paper (for register/state mapping).
- **Environments:** Windows 10 Education & Enterprise Evaluation setups for binary auditing, plus Arch Linux environments.
---

## [0x03] Active Research Areas
- **Microarchitectural & Hardware-Level Defense:** Exploiting raw CPU instructions, timing anomalies, cache behaviors, and hardware internals to detect debuggers, sandboxes, and execution tampering without API dependencies.
- **Memory & Execution Integrity:** Implementing custom, math-driven anti-tamper mechanisms, stack protections, and user/kernel-space anomaly detection.
- **Network Telemetry:** Auditing raw network sockets and exploring dynamic packet routing behaviors.

---

## [0x04] Connect 

- **Email:** mutaz.billah.revas [at] gmail.com
- **LinkedIn:** [Mu'taz billah Boutaba](https://www.linkedin.com/in/mu-taz-billah-boutaba-39ab053a1/)

---
## [0x05] RESEARCH & ETHICAL DISCLAIMER 
All content, low-level analyses, assembly snippets, and defensive tools published on this profile are strictly intended for educational purposes, academic research, and defensive cybersecurity hardening.

* **Zero malicious intent.**
* **Conducted exclusively within isolated, controlled lab environments.**
* **Dedicated to understanding system internals and strengthening software resilience.**

## [0x06] CRYPTOGRAPHIC IDENTITY 
* **PGP Key ID:** `E5D946A47D862D93`
* **PGP Fingerprint:** `8E08 E50C F25C 5130 CB33 5B93 E5D9 46A4 7D86 2D93`

