---
title: "Demystifying the Red Zone: Optimizing Leaf Functions"
date: 2026-07-07
draft: false
tags: ["red zone", "assembly", "stack"]
---

Recently I've been learning Assembly language. Specifically focused on x86-64, using the GNU Assembler (GAS), in Intel syntax. I guess it's my way of rebelling against AI: the higher-level they try to take me, the deeper down the stack I dive. If I get pushed any further, I will have no choice but to learn machine code.

> **TL;DR:** The Red Zone is a 128-byte region just below the stack pointer that the System V ABI guarantees won't be clobbered by asynchronous kernel writes (like signal frames). This lets leaf functions skip stack-pointer bookkeeping. In this post I show the optimization in compiled output, then prove the guarantee empirically by triggering a signal and watching which stack bytes survive.

Actually, I've been quite enjoying learning how the metal works, I'm not doing it *just* out of spite. Something that has piqued my interest in the last few days is **The Red Zone**, which isn't as scary as it sounds. The Red Zone is a 128-byte "safe area" of an application's stack memory. It is supported by x86-64 Linux and Mac, and defined in the System V Application Binary Interface (ABI). It is also supported by ARM64 Mac, although not ARM64 Linux.

> The System V ABI is a set of specifications that dictate object file formats, executable formats, dynamic linking semantics, and processor-specific calling conventions.

Stack memory is used for function-local memory. It is very fast and simple to allocate: just decrement the stack pointer to allocate bytes and increment it to deallocate. While the default maximum stack-size assigned to an application varies from 1-8 MB, depending on the platform and whether it is the main thread or a spawned thread, the kernel does not reserve the entire amount upfront. Instead, it depends upon the stack pointer to know how much stack memory the application is actually using.

> In modern system architectures, stack memory usually grows downwards (towards lower memory addresses), thus allocating requires (somewhat confusingly) decrementing the stack pointer.

Therefore, while nothing stops you from writing to memory below the stack pointer, the kernel assumes this space is unused and may overwrite it at any time. One such example of this occurring is during POSIX signals, implemented by Linux and Mac. Used to communicate asynchronous events, signals pause the execution of your code mid-function, and run the signal handler, before resuming. For example, the `ctrl+c` shortcut sends the `SIGINT` signal. For a full list of signals on Linux see [here](https://man7.org/linux/man-pages/man7/signal.7.html) or run `kill -l` on your own terminal.

While the default behavior of `SIGINT` is to terminate the program, if you implement a signal handler, you can use it to do a graceful shutdown of your application, or if you like, nothing at all. If your application does not terminate during the signal handler, it resumes the function it was running before the interruption. In order to save the state of the application before the interruption, the kernel stores the signal frame onto the user-space stack. This includes the instruction pointer, CPU flags and registers. Therefore, if you haven't been diligent with your stack pointer, your program's memory can be overwritten.

> Note: `SIGINT` is not the same as a hardware interrupt, such as keyboard press or timer. While a hardware interrupt also saves the context of the running user-space app onto the stack, it saves it to the kernel stack. However, a signal frame must be saved to the user stack, as the signal handler runs in user-space.

However, systems that implement the Red Zone, provide a 128-byte safety buffer in the user stack. They pledge that when the kernel asynchronously writes to the user stack, it will land below the red zone, leaving the 128 bytes just beneath the stack pointer untouched. Therefore, when coding a leaf function (a function that does not call other functions), you can be lazy and skip the stack bookkeeping, assuming you're using at most 128 bytes. It must be a leaf function, because otherwise the next function it calls would overwrite the stack.

```text
   higher addresses
        │
        ▼  (stack grows down)
 ┌────────────────────────────┐
 │   ... caller's frame ...   │
 ├────────────────────────────┤ ← rsp  (top of stack)
 │                            │
 │   RED ZONE  (128 bytes)    │   safe: the kernel won't touch this
 │                            │
 ├────────────────────────────┤ ← rsp - 128
 │   signal frame lands here  │   clobbered on async delivery
 │   ... and below ...        │
 └────────────────────────────┘
        │
   lower addresses
```

Why does skipping some simple pointer increments and decrements even matter? At first, it might even sound like it's encouraging sloppiness. But the Red Zone actually allows for an optimization. Imagine a small, yet frequently called function: stack bookkeeping could represent a significant percentage of its total instructions. I used Gemini to help come up with an ideal function to illustrate the optimization (hey, I never claimed to be an AI hater). I needed a function that, when compiled with optimizations, met all of the following requirements:

- Is a leaf function.
- Cannot be optimized to use registers instead of the stack (usually done by using dynamic indexing).
- Uses at most 128 bytes of stack memory, so that it fits within the Red Zone.
- Has a low number of instructions, so that any potential stack bookkeeping would represent a significant portion of total instructions.
- Ideally uses general purpose registers, as I have not yet studied the SIMD registers.

Thanks to the magic of statistical next-token prediction, I have come up with the following example in C. A simplified proof-of-work function, intended to be brute forced on the client side and verified once on the server:

```C
#include <stdint.h>

// A lightweight Proof-of-Work hashing function.
// The client must brute-force 'nonce' until the result ends in 0x0000.
// The server runs this exactly ONCE to verify the answer.
uint64_t verify_pow_hash(uint64_t session_id, uint64_t nonce) {
    // Exactly 64 bytes of local state, perfect for the Red Zone
    uint64_t state[8];
    
    // 1. Non-linearly mix the session_id and nonce
    uint64_t mix = session_id + nonce;
    mix ^= (session_id * 0x9E3779B185EBCA87ULL);
    mix ^= (nonce << 13) | (nonce >> 51);
    
    // 2. Expand into the 64-byte block
    for (int i = 0; i < 8; i++) {
        mix ^= mix << 13;
        mix ^= mix >> 7;
        mix ^= mix << 17;
        state[i] = mix;
    }
    
    // 3. Scramble and fold the generated state block into a final 64-bit hash
    uint64_t hash = nonce;
    for (int i = 0; i < 4; i++) {
        hash ^= state[hash & 7];
        hash = (hash << 11) | (hash >> 53);
    }
    
    return hash;
}
```

Compiling with x86-64 gcc 15.2 (with optimization `-O2`), we get:

```GAS
verify_pow_hash:
        movabs  rdx, -7046029288634856825
        lea     rax, [rdi+rsi]
        lea     rcx, [rsp-72]
        imul    rdi, rdx
        xor     rax, rdi
        mov     rdi, rsi
        rol     rdi, 13
        xor     rdi, rax
.L2:
        mov     rdx, rdi
        add     rcx, 8
        sal     rdx, 13
        xor     rdx, rdi
        mov     rax, rdx
        shr     rax, 7
        xor     rax, rdx
        mov     rdi, rax
        sal     rdi, 17
        xor     rdi, rax
        lea     rax, [rsp-8]
        mov     QWORD PTR [rcx-8], rdi
        cmp     rax, rcx
        jne     .L2
        mov     eax, 4
.L3:
        mov     rdx, rsi
        and     edx, 7
        xor     rsi, QWORD PTR [rsp-72+rdx*8]
        rol     rsi, 11
        sub     eax, 1
        jne     .L3
        mov     rax, rsi
        ret
```

The equivalent assembly output compiling with MinGW gcc 15.2 (with optimization `-O2`), we get:

```GAS
verify_pow_hash:
        sub     rsp, 72
        lea     rax, [rcx+rdx]
        mov     r9, rdx
        mov     r8, rsp
        movabs  rdx, -7046029288634856825
        imul    rcx, rdx
        xor     rax, rcx
        mov     rcx, r9
        rol     rcx, 13
        xor     rcx, rax
.L2:
        mov     rdx, rcx
        add     r8, 8
        sal     rdx, 13
        xor     rdx, rcx
        mov     rax, rdx
        shr     rax, 7
        xor     rax, rdx
        mov     rcx, rax
        sal     rcx, 17
        xor     rcx, rax
        lea     rax, 64[rsp]
        mov     QWORD PTR -8[r8], rcx
        cmp     rax, r8
        jne     .L2
        mov     eax, 4
.L3:
        mov     rdx, r9
        and     edx, 7
        xor     r9, QWORD PTR [rsp+rdx*8]
        rol     r9, 11
        sub     eax, 1
        jne     .L3
        mov     rax, r9
        add     rsp, 72
        ret
```

The main difference (besides some minor syntax differences and altered register argument order) is the addition of `sub rsp, 72` and `add rsp, 72`. Two out of 34 instructions are just incrementing and decrementing the stack pointer, representing 6% of the function's instructions. This is not a negligible amount, though I'm certain that a smarter person than I am could come up with better examples. Of course, not all instructions are created equal; they don't all take the same number of CPU cycles, so the percentage reduction in instructions does not equal the same percentage increase in speed.

Nonetheless, this is exactly where it pays off: the client brute-forces `nonce` by calling this function millions of times in a tight loop, so shaving two instructions per call is measurable work saved. The server, by contrast, runs it just once to verify and would never notice.

> These assembly outputs were created by [Godbolt](https://godbolt.org/), a website for easily compiling to assembly with hundreds of different compilers/versions. It removes all the boilerplate, linking code, etc., so you can just focus on the instructions themselves.

The designers of the Windows architecture choose to forego the Red Zone, prioritizing strict boundaries to make the stack fully observable for debugging and unwinding. Instead, in Windows function callers must pre-allocate a 32-byte "shadow space" for use by the callee. However, "shadow space" is not intended as a general-purpose local variable area like the Red Zone, but is reserved for spilling the four register arguments into the stack.

Now that we've seen how the Red Zone can optimize leaf functions, I also wanted to demonstrate its protective wall in action. We can write some code that triggers a `SIGINT` (or any other signal which supports handlers), and then examine the stack to see the memory beyond the Red Zone get crushed, while memory within 128 bytes of the stack pointer remains untouched.

Since writing to memory at offsets from the stack pointer cannot be done directly in C, and I'm not a fan of the syntax of inline assembly, this exercise will be done in pure assembly. But, even with basic x86-64 assembly knowledge, it should be simple to read.

However, I will still link against libc, to get access to `signal(int signum, sighandler_t handler)`, which registers the signal handler, and `printf()`. But, because of the call to `printf()`, my code is not a leaf function, and therefore I will decrement and increment the stack pointer before and after printing, to protect the test data from `printf()`'s stack usage. On the other hand, there's no need to do the same around the syscalls which trigger the signal, as syscalls do not write to the user space stack.

```GAS
.intel_syntax noprefix
.global main
.extern printf, signal

# Constants for our stack offsets
.equiv RED_ZONE_OFFSET, 128
.equiv DOOMED_OFFSET, 1024

# MACRO: Print Stack State
# Arg 1: format_string (label to the format string)
.macro PRINT_STACK_STATE format_string
    lea rdi, [rip + \format_string]
    mov esi, RED_ZONE_OFFSET
    mov edx, dword ptr [rsp - RED_ZONE_OFFSET]
    mov ecx, DOOMED_OFFSET
    mov r8d, dword ptr [rsp - DOOMED_OFFSET]
    xor eax, eax                # 0 floating point args (required for variadic functions)
    sub rsp, DOOMED_OFFSET      # temporarily move stack pointer to protect data
    call printf
    add rsp, DOOMED_OFFSET      # restore rsp
.endm

.section .rodata
fmt_before:
    .string "--- BEFORE SIGNAL ---\nInside Red Zone [rsp-%d]: 0x%X\nOutside Red Zone [rsp-%d]: 0x%X\n\n"
fmt_after:
    .string "--- AFTER SIGNAL  ---\nInside Red Zone [rsp-%d]: 0x%X\nOutside Red Zone [rsp-%d]: 0x%X\n\n"

.section .text
empty_handler:
    ret     # Do nothing, just resume where we were interrupted

main:
    # Align stack at entry. The call to main pushed the 8-byte return address,
    # so subtracting 8 brings rsp back to a 16-byte boundary to support further function calls.
    sub rsp, 8

    # Register the signal handler: signal(SIGINT, empty_handler)
    mov rdi, 2                  # SIGINT
    lea rsi, [rip + empty_handler]
    call signal

    # Write our test values to the stack
    mov dword ptr [rsp - RED_ZONE_OFFSET], 0xCAFEBABE  # Safe
    mov dword ptr [rsp - DOOMED_OFFSET], 0xDEADBEEF    # Doomed

    # Print stack (before signal)
    PRINT_STACK_STATE fmt_before

    # Get our own PID
    mov eax, 39                # sys_getpid = 39
    syscall

    # Send SIGINT to ourselves (simulates pressing ctrl+c)
    mov edi, eax                # arg 1: pid
    mov esi, 2                  # arg 2: SIGINT
    mov eax, 62                 # sys_kill = 62
    syscall                     # OS build the signal frame here

    # Print stack (after signal)
    PRINT_STACK_STATE fmt_after
    
    # Clean up our initial stack alignment before returning
    add rsp, 8
    xor eax, eax                # return 0
    ret
```

After assembling and running this, I get the following output:

```text
--- BEFORE SIGNAL ---
Inside Red Zone  [rsp-128]: 0xCAFEBABE
Outside Red Zone [rsp-1024]: 0xDEADBEEF

--- AFTER SIGNAL  ---
Inside Red Zone  [rsp-128]: 0xCAFEBABE
Outside Red Zone [rsp-1024]: 0x54C414E
```

We have now seen the Red Zone in action!

> Note: I initially tried placing the doomed data right at the border of the red zone `rsp-132` but the kernel refused to overwrite it. At `rsp-142` it would be inconsistently clobbered, because the exact location of the kernel's signal frame isn't fixed. Setting it to `rsp-256` gave me consistent results, but it was always `0x0`. Finally, `rsp-1024` gave me seemingly random data. Moral of the story: the first 128 bytes are a formal guarantee, beyond that, anything goes.

By the way, if you don't want to use syscalls to send yourself the signal, you can instead create an infinite loop after the first print call, press `ctrl+c` to send `SIGINT`, then use the handler to set a variable to escape from the loop. The end-result will be the same.

Prefer a walkthrough? You can also watch a video version of this article where I break down the assembly line line by line:

{{< youtube eNtc9-hw8uk >}}