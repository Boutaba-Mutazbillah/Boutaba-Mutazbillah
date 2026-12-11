# mu'taz billah boutaba

```assembly
bits 64
default rel

section .data
    mutaz db 0x4d, 0x75, 0x27, 0x74, 0x61, 0x7a, 0x20, 0x62, 0x69, 0x6c, 0x6c, 0x61, 0x68, 0x20, 0x42, 0x6f, 0x75, 0x74, 0x61, 0x62, 0x61, 0x00
    times 10 db 0x00

section .text
    global start

start:
    lea rsi, [mutaz]
    movdqu xmm0, [rsi]
    movdqu xmm1, [rsi + 8]
    movdqu xmm2, [rsi + 16]
    movaps xmm3, xmm0
    movaps xmm4, xmm1
    movaps xmm5, xmm2
    movaps xmm0, xmm4
    movaps xmm1, xmm5
    movaps xmm2, xmm3
    movdqu [rsi], xmm2
    movdqu [rsi + 8], xmm0
    movdqu [rsi + 16], xmm1
    pxor xmm0, xmm0
    pxor xmm1, xmm1
    pxor xmm2, xmm2
    pxor xmm3, xmm3
    pxor xmm4, xmm4
    pxor xmm5, xmm5
    xor rsi, rsi
    xor eax, eax
    ret
```

# mu'taz billah boutaba

hi, i'm mutaz billah boutaba from algeria. i spend my time learning low level programming, reverse engineering, and understanding the internal details of the windows system from level three to level zero.

---

## my method

i learn by going directly to how windows actually works from the inside, from user mode all the way down to ring 0.

whenever i come across a new low-level concept or kernel behavior i break it down to understand it well, then i write a small and lightweight assembly tool to test it and interact directly with the system.

i avoid heavy apis and pre built libraries and rely directly on cpu instructions registers, and the stack to keep my code clean and fast.

after i build a small stealth or experimental tool, i run it inside debuggers like x64dbg or windbg and watch all its actions using system monitors. i track the registers, memory, and kernel behavior to see what traces it leaves behind.

during every test, i keep a paper notebook next to me to write down register states, sketch out the stack, and take notes alongside my digital logs.

once i understand how that tool behaves, i build a second tool to detect or block it, and i keep pushing both sides in a constant loop to master how things really work.


---

## featured projects

 **[oba64 - x64 Opcode Bounds Auditor](https://github.com/Boutaba-Mutazbillah/oba64_x64-Opcode-Bounds-Auditor)**
 
 **[LDEE - Localized Dynamic Encryption Engine x86 Suite](https://github.com/Boutaba-Mutazbillah/LDEE-Localized-Dynamic-Encryption-Engine-x86-Suite)**
 
 **[RSPA - Raw Stream Packet Analyzer](https://github.com/Boutaba-Mutazbillah/RSPA-Raw-Stream-Packet-Analyzer)**
 
 **[Anti-Tamper Shadow Check](https://github.com/Boutaba-Mutazbillah/anti-tamper-shadow-check)**
 
 **[rdtsc-test](https://github.com/Boutaba-Mutazbillah/rdtsc-test)**

---
```assembly
bits 64
default rel

section .data
    languages  db 'x86_64 assembly (direct cpu & hardware logic)', 0
    system  db 'windows 10 education', 0
    stack  dq 0x34365f3638782020, 0x4d53414e2f53414d, 0x30315f4e49572020

section .text
global boutaba

boutaba:
    lea r8, [rel languages]
    lea r9, [rel system]
    movdqu xmm0, [rel stack]
    movdqu xmm1, [r8]
    movdqu xmm2, [r9]
    movaps xmm3, xmm1
    pxor xmm3, xmm2
    pxor xmm3, xmm0
    movq r15, xmm3
    pxor xmm0, xmm0
    pxor xmm1, xmm1
    pxor xmm2, xmm2
    pxor xmm3, xmm3
    xor r8, r8
    xor r9, r9
    xor r15, r15
    xor eax, eax
    ret
```

## my tools

when i write and test code i mostly use x86 and x86_64 assembly.

i sometimes use the masm32 editor just to write nasm code then i copy it over to notepad++ where i assemble and link everything directly without using any other place.

i also use cpu stress to see how my code handles heavy processor load.

for debugging and tracing i use x96dbg ( x64dbg and x32dbg ) and ollydbg for user mode analysis register tracing and binary patching and windbg when i need to look deep into the system and kernel.

i also use gobug and simpleprogramdebugger for quick flow tracking and crash checks plus debugview to watch live debug output.

when i want to see what is happening inside memory, the registry, or the network, i use vmmap and handlecountersview to check memory layouts and open handles. i use process explorer, process monitor, autoruns, and regscanner to watch live processes, threads, file and registry activity, startup entries, and deep registry values, along with tcpview and wireshark to watch active connections and packets.

and regscanner to watch live processes, threads file and registry activity, startup entries and deep registry values along with tcpview and wireshark to watch active connections and packets.

i run everything on windows 10 education, and i keep pen and paper next to me to draw the registers and the stack.

---

## what i am researching

right now i spend my time working across all levels of user mode ( ring 3) while diving deep into the windows kernel ( ring 0) on a daily basis.

i focus on building lightweight precise assembly tools that interact directly with system internals studying how stealth execution flow and memory behave across both spaces.

alongside that i work on the defensive side by watching the traces these tools leave behind and building small detection mechanisms to spot and counter low level anomalies from the inside.

---

## contact

x (twitter): [Boutaba Mu'taz billah](https://x.com/boutaba_mutaz_b)

email: mutazbillah50 [at] gmail.com

instagram: [boutaba.mutaz.b](https://www.instagram.com/boutaba.mutaz.b/)

---

## disclaimer

everything i share here is just for learning research and defensive security.

i run all my tests locally inside my own isolated lab.

## pgp key

key id: `2FA9FBFFF9E3C7C5`

fingerprint: `143E 8124 9735 433C 82E4 180B 2FA9 FBFF F9E3 C7C5`

---

