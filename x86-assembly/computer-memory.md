# Computing 101 — Understanding Computer Memory

## 1. Why Memory Exists: The Memory Hierarchy

The **Central Processing Unit (CPU)** needs somewhere to temporarily store information while executing instructions.

Two important places where it stores information are registers and RAM.

### Registers

- Registers are tiny, extremely fast storage locations inside the CPU.
- In x86-64, there are 16 general-purpose registers, including `rax`, `rdi`, `rsi` and `rdx`.
- Registers are very fast, but their storage capacity is limited.

### RAM (Random Access Memory)

- RAM provides much more storage space than registers.
- It holds data and instructions that programs need while running.
- RAM is slower than registers but can store significantly more information.

**The main difference:**

Registers are faster but smaller. RAM is larger but slower.

Think of registers as a small desk where you keep the things you're currently working with, while RAM is a much larger storage room.

---

## 2. Understanding Memory and Memory Addresses

Computer memory contains many individual storage locations.

Each location has a numerical identifier called a **memory address**.

For example:

| Memory address | Stored value |
|---|---:|
| 31337 | 42 |
| 31338 | 15 |
| 31339 | 90 |

Think of memory addresses as house numbers:

- The address identifies a location.
- The value is the information stored at that location.

### Important definitions

**Memory:** A place where a computer stores data that programs need while running.

**Memory address:** A numerical location used to identify a particular position in memory.

**Memory contents:** The actual data stored at a memory address.

### What does RAM capacity mean?

When a laptop is advertised as having 4GB, 8GB or 16GB RAM, those numbers describe the total capacity of its physical RAM.

They do not describe the number of memory addresses.

---

## 3. Understanding Square Brackets `[ ]`

In x86-64 assembly, square brackets indicate that we want to access the contents of a memory location.

Compare these two instructions:

### Without brackets

```asm
mov rdi, 31337
```

This puts the number `31337` directly into the `rdi` register.

Result:

```text
RDI = 31337
```

### With brackets

Imagine memory looks like this:

| Address | Value |
|---|---:|
| 31337 | 42 |

Now consider:

```asm
mov rdi, [31337]
```

This tells the CPU:

1. Go to memory address `31337`.
2. Read the value stored there.
3. Put that value into `rdi`.

Result:

```text
RDI = 42
```

**Remember:**

- `31337` means the number itself.
- `[31337]` means the data stored at memory address 31337.

Square brackets mean we are accessing memory, rather than simply using a number.

---

## 4. Moving Data Into Memory

We can also use `mov` to store data in memory.

For example:

```asm
mov BYTE PTR [31337], 50
```

This means: store the value `50` at memory address `31337`, using one byte.

The `BYTE PTR` tells the assembler how much memory to write.

Note: This is an illustration of the syntax. The address must refer to writable memory for the instruction to work successfully.

---

## 5. Linux x86-64 System Call Registers

A system call allows a program to request a service from the Linux operating system.

For example, a program can request that Linux:
- Read data.
- Write data.
- Open a file.
- Close a file.
- Exit a program.

In Linux x86-64, specific registers carry the system call information.

| Register | Purpose |
|---|---|
| `RAX` | Contains the system call number |
| `RDI` | Contains the first argument |
| `RSI` | Contains the second argument |
| `RDX` | Contains the third argument |
| `R10` | Contains the fourth argument |
| `R8` | Contains the fifth argument |
| `R9` | Contains the sixth argument |

The system call number tells Linux which service the program wants.

The argument registers provide the information needed by that service.

---

## 6. Common Linux x86-64 System Calls

Linux has many system calls. Each has its own number.

Here are some useful ones:

| Number | System call | Purpose |
|---:|---|---|
| 0 | `read` | Read data |
| 1 | `write` | Write data |
| 2 | `open` | Open a file |
| 3 | `close` | Close a file |
| 9 | `mmap` | Map memory |
| 10 | `mprotect` | Change memory permissions |
| 39 | `getpid` | Get the current process ID |
| 60 | `exit` | Terminate the calling thread |
| 231 | `exit_group` | Terminate all threads in the process |

**Important:** `60` is not the number for every system call. It is specifically the number for `exit` on Linux x86-64.

### Example: Exiting a program

```asm
mov rax, 60
mov rdi, 0
syscall
```

What happens?

1. `mov rax, 60` — selects the `exit` system call.
2. `mov rdi, 0` — sets the exit status to `0`.
3. `syscall` — asks Linux to perform the operation.

An exit status of `0` conventionally means success.

## Pointers and Dereferencing

### 1. Why use registers to store memory addresses?

Instead of writing an actual memory address directly into every instruction, we can store the address inside a register and use that register to access memory.

Example:

```asm
mov rax, 133700
mov rdi, [rax]
```

The first instruction stores the memory address `133700` in RAX.

The second instruction uses the address stored in RAX to access memory and load its contents into RDI.

### 2. What is a pointer?

A pointer is a value that holds a memory address.

For example:

```asm
mov rax, 133700
```

RAX now contains the address `133700`.

Because RAX holds the address of our data, we say that RAX is pointing to that data.

### 3. What is dereferencing?

Dereferencing means using a pointer to access the data stored at the memory address it contains.

Example:

```asm
mov rdi, [rax]
```

If RAX contains `133700` and memory address `133700` contains `42`, RDI receives `42`.

### 4. Registers are general-purpose

Registers can hold different values depending on what a program needs.

For example:
- RAX can hold a system call number.
- RAX can hold a memory address.
- RAX can hold an ordinary number.

The CPU uses the value according to the instruction being executed.

### 5. Important distinction

```asm
mov rdi, rax
```

Copies the value inside RAX into RDI.

```asm
mov rdi, [rax]
```

Uses the value inside RAX as a memory address and loads the contents of that address into RDI.

## Register Copying and Reuse in x86-64 Assembly

The `mov` instruction copies a value from a source into a destination.

**Syntax:**
```asm
mov destination, source
```

### 1. Copying Between Registers

```asm
mov rax, 34
mov rdi, rax
```

Result:
- RAX = 34
- RDI = 34

RAX keeps its value because we only copied its contents into RDI.

### 2. Overwriting a Register

```asm
mov rax, 34
mov rax, 36
```

Result:
- RAX = 36

The previous value (34) is replaced by 36 because both instructions use RAX as the destination.

### 3. Important Points

- The destination receives the new value.
- The source remains unchanged.
- Copying does not remove the value from the source.
- Registers can be reused for different purposes.
- `mov rax, [rax]` reads the value at the memory address stored in RAX and replaces RAX with that value.

**Key takeaway:** Always identify the source and destination when reading an assembly instruction. This helps you track what happens to each register.

## Memory Offsets in x86-64 Assembly

A **memory offset** is the distance, measured in bytes, from a starting memory address to another location.

We use offsets when the data we need is not stored directly at the address held by a pointer.

### 1. Understanding offsets

Suppose RDI contains address `5000`.

| Memory address | Stored value |
|---|---:|
| 5000 | 10 |
| 5001 | 20 |
| 5002 | 30 |
| ... | ... |
| 5008 | 90 |

The value we need is stored at address `5008`, which is 8 bytes ahead of `5000`.

### 2. Accessing data using an offset

```asm
mov rdi, 5000
mov rsi, [rdi+8]
```

What happens?

1. `mov rdi, 5000` puts address 5000 into RDI.
2. `[rdi+8]` calculates 5000 + 8 = 5008.
3. The CPU reads the data at address 5008.
4. The retrieved value is placed in RSI.

Final result:

```text
RDI = 5000
RSI = 90
```

RDI remains unchanged because RSI is the destination.

### 3. Important distinctions

```asm
mov rsi, [rdi]
```
Accesses the memory address stored in RDI.

```asm
mov rsi, [rdi+1]
```
Accesses one byte after the address stored in RDI.

```asm
mov rsi, [rdi+8]
```
Accesses eight bytes after the address stored in RDI.

### Key points

- An offset tells the CPU how far from a starting address to access memory.
- Memory offsets are measured in bytes.
- `[register+offset]` accesses memory at the calculated address.
- Using an offset does not change the original pointer register.
- The destination register receives the retrieved data.
- The calculated memory address must be valid and readable.

**Key takeaway:** A pointer tells us where to start, while an offset tells us how far from that starting point to access memory.