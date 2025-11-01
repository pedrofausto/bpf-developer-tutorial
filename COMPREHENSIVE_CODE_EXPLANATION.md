# eBPF Developer Tutorial: Comprehensive Code Explanation
## A Ground-Up Guide to Understanding the Repository

This document provides a comprehensive explanation of the eBPF Developer Tutorial repository, designed for those with Linux knowledge but new to kernel development and eBPF.

---

## Table of Contents

1. [What is eBPF and Why Does It Matter?](#1-what-is-ebpf-and-why-does-it-matter)
2. [Repository Overview and Learning Path](#2-repository-overview-and-learning-path)
3. [How eBPF Programs Work: The Big Picture](#3-how-ebpf-programs-work-the-big-picture)
4. [The Build System: From Source to Running Program](#4-the-build-system-from-source-to-running-program)
5. [Core Concepts and Technologies](#5-core-concepts-and-technologies)
6. [Tutorial Progression: Examples Explained](#6-tutorial-progression-examples-explained)
7. [Advanced Topics](#7-advanced-topics)
8. [Development Frameworks Compared](#8-development-frameworks-compared)

---

## 1. What is eBPF and Why Does It Matter?

### The Fundamental Problem

Traditionally, if you wanted to observe, modify, or extend kernel behavior, you had three options:

1. **Modify kernel source and recompile** - Extremely time-consuming, requires deep expertise
2. **Load kernel modules** - Dangerous (can crash the system), requires root, hard to distribute
3. **User-space tools** - Limited visibility into kernel operations, high overhead

All of these approaches have significant drawbacks for modern cloud-native and production systems.

### eBPF: The Revolutionary Solution

**eBPF (extended Berkeley Packet Filter)** is a revolutionary technology that allows you to run **safe, sandboxed programs directly in the Linux kernel** without modifying kernel source code or loading dangerous kernel modules.

Think of eBPF as a "safe virtual machine inside the kernel" that:
- Runs your custom code at kernel-level performance
- **Verifies safety before execution** (prevents crashes, infinite loops, illegal memory access)
- Operates with minimal overhead
- Allows dynamic loading and unloading
- Works across different kernel versions (thanks to CO-RE technology)

### Real-World Impact

eBPF is not just theoretical - it's deployed at massive scale:

- **Every Android phone** uses eBPF for network and power optimization
- **Google** uses it for security auditing, packet processing, and performance monitoring across their entire infrastructure
- **Meta (Facebook)** runs eBPF-based CPU schedulers on over **1 million machines in production**
- **Netflix** leverages it for network traffic analysis
- **Cloudflare** uses it to protect millions of websites from DDoS attacks

### What Can eBPF Do?

**Observability & Tracing:**
- Monitor system calls, function calls, network traffic
- Profile CPU usage and memory allocation
- Trace application behavior (Java, Go, Rust, etc.)

**Networking:**
- High-speed packet processing (24 million packets/sec per core with XDP)
- Load balancing
- Firewalls and DDoS protection
- Traffic control

**Security:**
- Real-time security monitoring
- Syscall filtering
- Intrusion detection
- Runtime security policies

**System Optimization:**
- Custom CPU schedulers (since kernel 6.12)
- Memory management
- I/O optimization

---

## 2. Repository Overview and Learning Path

This repository contains **50 complete eBPF examples** (lessons 0-49) progressing from absolute beginner to expert level.

### Repository Structure

```
bpf-developer-tutorial/
├── src/
│   ├── 0-introduce/          # Concepts and introduction
│   ├── 1-helloworld/          # First eBPF program
│   ├── 2-kprobe-unlink/       # Kernel function tracing
│   ├── ...
│   ├── 11-bootstrap/          # Complete libbpf application
│   ├── ...
│   ├── 21-xdp/                # High-performance networking
│   ├── ...
│   ├── 44-scx-simple/         # Custom CPU scheduler
│   ├── 47-cuda-events/        # GPU tracing
│   └── third_party/           # Dependencies
│       ├── libbpf/            # Core eBPF library
│       ├── bpftool/           # BPF program introspection
│       ├── blazesym/          # Symbol resolution for profiling
│       └── vmlinux/           # Kernel headers for CO-RE
```

### Learning Path Tiers

**Tier 1: Absolute Beginner (Lessons 0-1)**
- What is eBPF and why use it?
- Development environment setup
- First "Hello World" program

**Tier 2: Beginner Basics (Lessons 2-10)**
- Tracing techniques: kprobes, uprobes, tracepoints
- Data collection: maps, ring buffers, perf events
- Simple system call monitoring

**Tier 3: Intermediate (Lessons 11-21)**
- Complete libbpf project development
- Performance profiling and analysis
- Network observability (TCP monitoring)
- High-performance packet processing (XDP)

**Tier 4: Advanced (Lessons 22-42)**
- Security applications
- Complex application tracing (Java GC, Go routines)
- System call modification
- Load balancers and advanced networking

**Tier 5: Expert (Lessons 43-49)**
- Custom kernel schedulers
- GPU and hardware tracing
- Experimental kernel features
- Userspace eBPF runtimes

---

## 3. How eBPF Programs Work: The Big Picture

### The Two-Part Architecture

Every eBPF application consists of **two components**:

```
┌─────────────────────────────────────────────────────┐
│                   USER SPACE                        │
│                                                     │
│  ┌─────────────────────────────────────┐           │
│  │   User-Space Program (.c/.go/.rs)   │           │
│  │                                      │           │
│  │  - Load eBPF program                │           │
│  │  - Attach to hooks                  │           │
│  │  - Read data from maps/ringbuf      │           │
│  │  - Display results                  │           │
│  └──────────────┬──────────────────────┘           │
│                 │                                   │
└─────────────────┼───────────────────────────────────┘
                  │ (system calls)
┌─────────────────┼───────────────────────────────────┐
│                 ▼                                   │
│  ┌─────────────────────────────────────┐           │
│  │    eBPF Virtual Machine              │           │
│  │    (verifier + JIT compiler)         │           │
│  └──────────────┬──────────────────────┘           │
│                 │                                   │
│                 ▼                                   │
│  ┌─────────────────────────────────────┐           │
│  │   Kernel-Space eBPF Program         │           │
│  │   (.bpf.c compiled to bytecode)     │           │
│  │                                      │           │
│  │  Attached to:                        │           │
│  │  - Syscalls (tracepoints)            │           │
│  │  - Kernel functions (kprobes)        │           │
│  │  - Network events (XDP, TC)          │           │
│  │  - User functions (uprobes)          │           │
│  │                                      │           │
│  │  Stores data in:                     │           │
│  │  - BPF maps (hash, array, etc.)      │           │
│  │  - Ring buffers                      │           │
│  │  - Perf event arrays                 │           │
│  └─────────────────────────────────────┘           │
│                 KERNEL SPACE                        │
└─────────────────────────────────────────────────────┘
```

### Component Details

**Kernel-Space Program (`*.bpf.c`)**
- Written in restricted C
- Compiled to eBPF bytecode
- Verified for safety by the kernel
- JIT-compiled to native machine code
- Runs when attached events occur

**User-Space Program (`*.c`, `*.go`, `*.rs`)**
- Written in any language with eBPF bindings
- Loads the eBPF bytecode into kernel
- Attaches programs to hooks
- Reads collected data
- Formats and displays output

### The eBPF Lifecycle

```
1. WRITE CODE
   ↓
2. COMPILE (.bpf.c → .bpf.o bytecode)
   ↓
3. GENERATE SKELETON (.bpf.o → .skel.h header)
   ↓
4. COMPILE USER-SPACE (links with skeleton)
   ↓
5. LOAD (user program loads bytecode to kernel)
   ↓
6. VERIFY (kernel verifier checks safety)
   ↓
7. JIT COMPILE (bytecode → native machine code)
   ↓
8. ATTACH (program attached to hooks)
   ↓
9. RUN (triggers on events)
   ↓
10. COLLECT DATA (via maps/ringbuf)
    ↓
11. DISPLAY (user-space formats output)
```

### Safety: The eBPF Verifier

Before running any eBPF program, the **verifier** checks:

- ✅ No infinite loops (all loops must have bounded iterations)
- ✅ No illegal memory access
- ✅ No dereferencing null pointers
- ✅ Program terminates (no hanging)
- ✅ Stack size limits respected
- ✅ Valid helper function usage
- ✅ Type safety

If verification fails, the program is **rejected** before it ever runs.

---

## 4. The Build System: From Source to Running Program

### The Compilation Pipeline

The build system uses a sophisticated pipeline to transform C code into running eBPF programs:

```
                    KERNEL SPACE

*.bpf.c  ──Clang──>  *.tmp.bpf.o  ──bpftool──>  *.bpf.o
(BPF code)          (bytecode)                 (CO-RE object)
                                                      │
                                                      │
                                                      ▼
                                              ┌──────────────┐
                                              │   bpftool    │
                                              │ gen skeleton │
                                              └──────────────┘
                                                      │
                                                      ▼
                                                  *.skel.h
                                            (skeleton header)
                                                      │
                    USER SPACE                        │
                                                      │
*.c  ────────────────────────────────────────────────┘
(user code)              │
                         ▼
                     GCC/Clang
                         │
                         ▼
                      *.o ──────> Executable
                         │        (final binary)
                         │
                   (links with)
                         │
                    libbpf.a
                 (static library)
```

### Makefile Walkthrough (from `src/11-bootstrap/Makefile`)

Let's break down how the Makefile orchestrates this build:

#### 1. Build Dependencies First

```makefile
# Build libbpf static library
$(LIBBPF_OBJ): $(wildcard $(LIBBPF_SRC)/*.[ch])
    $(MAKE) -C $(LIBBPF_SRC) BUILD_STATIC_ONLY=1 \
        OBJDIR=$(dir $@)/libbpf DESTDIR=$(dir $@) install

# Build bpftool
$(BPFTOOL):
    $(MAKE) -C $(BPFTOOL_SRC) bootstrap
```

**What happens:**
- Builds `libbpf.a` static library from third_party sources
- Builds `bpftool` utility for skeleton generation

#### 2. Compile BPF Code to Bytecode

```makefile
$(OUTPUT)/%.bpf.o: %.bpf.c $(LIBBPF_OBJ) $(VMLINUX)
    $(CLANG) -g -O2 -target bpf -D__TARGET_ARCH_$(ARCH) \
        $(INCLUDES) $(CLANG_BPF_SYS_INCLUDES) \
        -c $(filter %.c,$^) -o $(patsubst %.bpf.o,%.tmp.bpf.o,$@)
    $(BPFTOOL) gen object $@ $(patsubst %.bpf.o,%.tmp.bpf.o,$@)
```

**What happens:**
- `clang` compiles C code with `-target bpf` flag
- Creates temporary `.tmp.bpf.o` file
- `bpftool gen object` performs CO-RE relocations
- Produces final `.bpf.o` bytecode object

**Key flags:**
- `-target bpf`: Tell Clang to generate eBPF bytecode (not x86/ARM machine code)
- `-D__TARGET_ARCH_$(ARCH)`: Define target architecture for CO-RE
- `-O2`: Optimization level (eBPF verifier may reject `-O0` code)

#### 3. Generate Skeleton Header

```makefile
$(OUTPUT)/%.skel.h: $(OUTPUT)/%.bpf.o
    $(BPFTOOL) gen skeleton $< > $@
```

**What happens:**
- `bpftool` reads the compiled BPF object
- Generates a C header file with embedded bytecode
- Creates convenience functions for open/load/attach/destroy

**Example skeleton structure:**
```c
struct bootstrap_bpf {
    struct bpf_object *obj;
    struct {
        struct bpf_map *rb;           // ring buffer
        struct bpf_map *exec_start;   // hash map
    } maps;
    struct {
        struct bpf_program *handle_exec;
        struct bpf_program *handle_exit;
    } progs;
    // ... links, etc.
};

// Generated functions:
bootstrap_bpf__open();     // Parse BPF object
bootstrap_bpf__load();     // Load and verify
bootstrap_bpf__attach();   // Attach to hooks
bootstrap_bpf__destroy();  // Clean up
```

#### 4. Compile User-Space Code

```makefile
$(OUTPUT)/%.o: %.c $(wildcard %.h)
    $(CC) $(CFLAGS) $(INCLUDES) -c $(filter %.c,$^) -o $@
```

**What happens:**
- Normal C compilation of user-space code
- Includes the generated skeleton header
- No eBPF-specific compilation here

#### 5. Link Final Executable

```makefile
$(APPS): %: $(OUTPUT)/%.o $(LIBBPF_OBJ)
    $(CC) $(CFLAGS) $^ $(ALL_LDFLAGS) -lelf -lz -o $@
```

**What happens:**
- Links user object file with `libbpf.a`
- Adds required libraries: `libelf` (ELF parsing), `zlib` (compression)
- Produces final executable

### Key Technologies Used

**clang/LLVM:**
- eBPF is the only "architecture" that Clang can target that's a VM, not physical hardware
- The LLVM backend generates eBPF bytecode instructions

**bpftool:**
- Swiss Army knife for eBPF
- Generates skeletons (embeds bytecode in C headers)
- Performs CO-RE relocations
- Debugging and introspection (`bpftool prog list`, etc.)

**libbpf:**
- User-space library for managing eBPF programs
- Handles loading, verification, attachment
- Provides CO-RE support
- Manages maps and ring buffers

**vmlinux.h:**
- Single header containing all kernel type definitions
- Generated from kernel BTF (BPF Type Format)
- Enables CO-RE (Compile Once, Run Everywhere)
- Located in `src/third_party/vmlinux/<arch>/vmlinux.h`

### CO-RE: Compile Once, Run Everywhere

**The Problem:**
Different kernel versions have different struct layouts. For example:
```c
// Kernel 5.10
struct task_struct {
    int pid;
    char comm[16];
    // ... other fields
};

// Kernel 5.15 (field order changed!)
struct task_struct {
    char comm[16];
    int pid;
    // ... other fields
};
```

Traditional code would break when accessing `task->pid` across kernel versions.

**The CO-RE Solution:**

1. **BTF (BPF Type Format):** Kernel exposes its type information at runtime
2. **Relocations:** libbpf adjusts field accesses based on actual kernel layout
3. **BPF_CORE_READ() macro:** Safe field access with CO-RE support

```c
// This code works across kernel versions:
int pid = BPF_CORE_READ(task, pid);
```

At load time, libbpf:
- Reads kernel's BTF information
- Adjusts the bytecode to use correct offsets
- Your single compiled program works on different kernels!

---

## 5. Core Concepts and Technologies

### eBPF Program Types

eBPF programs are classified by where they attach in the kernel:

#### **kprobe / kretprobe**
*Dynamically instrument any kernel function*

```c
SEC("kprobe/do_unlinkat")
int BPF_KPROBE(do_unlinkat, int dfd, struct filename *name)
{
    // Called when do_unlinkat() is entered
    const char *filename = BPF_CORE_READ(name, name);
    bpf_printk("Unlinking file: %s\n", filename);
    return 0;
}

SEC("kretprobe/do_unlinkat")
int BPF_KRETPROBE(do_unlinkat_exit, long ret)
{
    // Called when do_unlinkat() returns
    bpf_printk("Unlink returned: %ld\n", ret);
    return 0;
}
```

**Use cases:** Tracing kernel functions, debugging, performance analysis
**Example:** `src/2-kprobe-unlink/` - Monitor file deletion

#### **uprobe / uretprobe**
*Instrument user-space functions*

```c
SEC("uprobe//bin/bash:readline")
int BPF_UPROBE(uprobe_readline, void *line)
{
    // Triggers when bash's readline() is called
    char str[80];
    bpf_probe_read_user_str(str, sizeof(str), line);
    bpf_printk("Bash command: %s\n", str);
    return 0;
}
```

**Use cases:** Application monitoring, library call tracing
**Example:** `src/5-uprobe-bashreadline/` - Capture bash commands

#### **tracepoint**
*Stable kernel instrumentation points*

```c
SEC("tp/syscalls/sys_enter_write")
int handle_tp(struct trace_event_raw_sys_enter *ctx)
{
    // Triggered on every write() syscall
    pid_t pid = bpf_get_current_pid_tgid() >> 32;
    bpf_printk("Process %d called write()\n", pid);
    return 0;
}
```

**Use cases:** System call monitoring, scheduler events
**Example:** `src/1-helloworld/` - Monitor write syscalls

#### **fentry / fexit**
*Faster alternative to kprobes (requires kernel 5.5+)*

```c
SEC("fentry/do_unlinkat")
int BPF_PROG(do_unlinkat, int dfd, struct filename *name)
{
    // Faster than kprobe, direct function call
    return 0;
}
```

**Use cases:** High-performance tracing
**Example:** `src/3-fentry-unlink/` - Fast file deletion monitoring

#### **XDP (eXpress Data Path)**
*Ultra-fast packet processing at NIC driver level*

```c
SEC("xdp")
int xdp_drop_tcp(struct xdp_md *ctx)
{
    void *data = (void *)(long)ctx->data;
    void *data_end = (void *)(long)ctx->data_end;

    // Parse Ethernet, IP, TCP headers
    // ... header parsing code ...

    // Drop all TCP packets
    return XDP_DROP;  // Drop before kernel stack
    // or XDP_PASS    // Allow to kernel
    // or XDP_TX      // Bounce back out same interface
    // or XDP_REDIRECT // Send to different interface
}
```

**Performance:** Up to **24 million packets/second per CPU core**
**Use cases:** DDoS mitigation, load balancing, firewalls
**Example:** `src/21-xdp/` - High-speed packet processing

#### **LSM (Linux Security Modules)**
*Security policy enforcement*

```c
SEC("lsm/socket_connect")
int BPF_PROG(restrict_connect, struct socket *sock)
{
    // Intercept all socket connection attempts
    // Check if connection should be allowed
    if (malicious_connection(sock)) {
        return -EPERM;  // Deny connection
    }
    return 0;  // Allow
}
```

**Use cases:** Runtime security policies, access control
**Example:** `src/19-lsm-connect/` - Network security monitoring

#### **TC (Traffic Control)**
*Packet processing at ingress/egress*

```c
SEC("tc")
int handle_ingress(struct __sk_buff *skb)
{
    // Process packets entering network device
    // Can modify, redirect, drop packets
    return TC_ACT_OK;  // or TC_ACT_SHOT (drop)
}
```

**Use cases:** QoS, traffic shaping, filtering
**Example:** `src/20-tc/` - Traffic control

### BPF Maps: Data Sharing Between Kernel and User Space

Maps are the primary mechanism for eBPF programs to:
1. Store state between invocations
2. Share data with user-space
3. Communicate between multiple eBPF programs

#### **BPF_MAP_TYPE_HASH**
*Hash table for key-value storage*

```c
struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __uint(max_entries, 8192);
    __type(key, pid_t);          // PID as key
    __type(value, u64);          // Timestamp as value
} exec_start SEC(".maps");

// Store data
u64 ts = bpf_ktime_get_ns();
bpf_map_update_elem(&exec_start, &pid, &ts, BPF_ANY);

// Retrieve data
u64 *start_ts = bpf_map_lookup_elem(&exec_start, &pid);
if (start_ts) {
    u64 duration = bpf_ktime_get_ns() - *start_ts;
}

// Delete data
bpf_map_delete_elem(&exec_start, &pid);
```

**Use cases:** Correlating entry/exit events, per-process state
**Example:** `src/6-sigsnoop/` - Track signal sending state
**Example:** `src/11-bootstrap/` - Track process lifetime

#### **BPF_MAP_TYPE_ARRAY**
*Fixed-size array (indexed by integer)*

```c
struct {
    __uint(type, BPF_MAP_TYPE_ARRAY);
    __uint(max_entries, 256);
    __type(key, u32);
    __type(value, u64);
} counters SEC(".maps");

// Access by index
u32 idx = 42;
u64 *val = bpf_map_lookup_elem(&counters, &idx);
if (val)
    (*val)++;
```

**Use cases:** Statistics counters, fixed configuration

#### **BPF_MAP_TYPE_RINGBUF**
*Modern, efficient ring buffer for streaming events*

```c
struct {
    __uint(type, BPF_MAP_TYPE_RINGBUF);
    __uint(max_entries, 256 * 1024);
} rb SEC(".maps");

// Reserve space
struct event *e = bpf_ringbuf_reserve(&rb, sizeof(*e), 0);
if (!e)
    return 0;

// Fill event data
e->pid = bpf_get_current_pid_tgid() >> 32;
e->timestamp = bpf_ktime_get_ns();
bpf_get_current_comm(&e->comm, sizeof(e->comm));

// Submit to user-space
bpf_ringbuf_submit(e, 0);
```

**Advantages over perf event arrays:**
- Better memory efficiency
- No per-CPU buffers
- Easier to use
- Lower overhead

**Example:** `src/8-exitsnoop/` - Monitor process exits
**Example:** `src/11-bootstrap/` - Stream process events

#### **BPF_MAP_TYPE_PERF_EVENT_ARRAY**
*Legacy event streaming (now superseded by ring buffers)*

```c
struct {
    __uint(type, BPF_MAP_TYPE_PERF_EVENT_ARRAY);
    __uint(key_size, sizeof(u32));
    __uint(value_size, sizeof(u32));
} events SEC(".maps");

// Send event
bpf_perf_event_output(ctx, &events, BPF_F_CURRENT_CPU,
                      &event, sizeof(event));
```

**Example:** `src/7-execsnoop/` - Capture process execution

### Helper Functions

eBPF programs can call **helper functions** provided by the kernel:

```c
// Get current process ID (PID is upper 32 bits, TID is lower 32 bits)
u64 pid_tgid = bpf_get_current_pid_tgid();
pid_t pid = pid_tgid >> 32;
u32 tid = (u32)pid_tgid;

// Get process name
char comm[16];
bpf_get_current_comm(comm, sizeof(comm));

// Get timestamp (nanoseconds since boot)
u64 ts = bpf_ktime_get_ns();

// Debug print (output to /sys/kernel/debug/tracing/trace_pipe)
bpf_printk("Debug: pid=%d, comm=%s\n", pid, comm);

// Read user-space memory safely
char buffer[80];
bpf_probe_read_user(buffer, sizeof(buffer), user_ptr);

// Read kernel memory safely (with CO-RE)
int value = BPF_CORE_READ(kernel_struct, field);

// Send signal to process
bpf_send_signal(SIGKILL);
```

**Important:** eBPF programs can only call approved helper functions. You cannot call arbitrary kernel functions or use standard library functions like `printf()`, `malloc()`, etc.

---

## 6. Tutorial Progression: Examples Explained

### Beginner: Hello World (Lesson 1)

**File:** `src/1-helloworld/minimal.bpf.c`

```c
#include <linux/bpf.h>
#include <bpf/bpf_helpers.h>

char LICENSE[] SEC("license") = "Dual BSD/GPL";

SEC("tp/syscalls/sys_enter_write")
int handle_tp(void *ctx)
{
    pid_t pid = bpf_get_current_pid_tgid() >> 32;
    bpf_printk("BPF triggered sys_enter_write from PID %d.\n", pid);
    return 0;
}
```

**What it does:**
1. Attaches to the `sys_enter_write` tracepoint (fires on every write() syscall)
2. Gets the current process ID
3. Prints a message to the kernel trace log

**Key concepts:**
- `SEC("tp/syscalls/sys_enter_write")`: Section macro tells eBPF where to attach
- `bpf_get_current_pid_tgid()`: Helper function to get PID/TID
- `bpf_printk()`: Debug output (limited, use ring buffers for production)

**Run it:**
```bash
cd src/1-helloworld
ecc minimal.bpf.c            # Compile
sudo ecli run package.json   # Load and run
# In another terminal:
sudo cat /sys/kernel/debug/tracing/trace_pipe
```

### Beginner: Kprobe - Monitor File Deletion (Lesson 2)

**File:** `src/2-kprobe-unlink/kprobe-link.bpf.c`

```c
SEC("kprobe/do_unlinkat")
int BPF_KPROBE(do_unlinkat, int dfd, struct filename *name)
{
    pid_t pid = bpf_get_current_pid_tgid() >> 32;
    const char *filename = BPF_CORE_READ(name, name);
    bpf_printk("KPROBE ENTRY pid = %d, filename = %s\n", pid, filename);
    return 0;
}

SEC("kretprobe/do_unlinkat")
int BPF_KRETPROBE(do_unlinkat_exit, long ret)
{
    pid_t pid = bpf_get_current_pid_tgid() >> 32;
    bpf_printk("KPROBE EXIT: pid = %d, ret = %ld\n", pid, ret);
    return 0;
}
```

**What it does:**
1. **kprobe** hooks the entry of `do_unlinkat()` kernel function
2. Reads the filename being deleted using CO-RE
3. **kretprobe** hooks the return, capturing success/failure

**Key concepts:**
- `BPF_KPROBE()`: Macro that automatically accesses function parameters
- `BPF_CORE_READ()`: Safe kernel memory read with CO-RE support
- `BPF_KRETPROBE()`: Macro for return probes, captures return value

**Test it:**
```bash
cd src/2-kprobe-unlink
make
sudo ./kprobe-link &
# In another terminal:
touch /tmp/test
rm /tmp/test   # Watch the kprobe output!
```

### Beginner: Hash Maps - Track Signal State (Lesson 6)

**File:** `src/6-sigsnoop/sigsnoop.bpf.c`

This example demonstrates **correlating entry and exit events** using a hash map:

```c
struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __uint(max_entries, 10240);
    __type(key, __u32);           // Thread ID
    __type(value, struct event);  // Signal info
} values SEC(".maps");

static int probe_entry(pid_t tpid, int sig)
{
    struct event event = {};
    __u64 pid_tgid = bpf_get_current_pid_tgid();
    __u32 tid = (__u32)pid_tgid;

    event.pid = pid_tgid >> 32;
    event.tpid = tpid;
    event.sig = sig;
    bpf_get_current_comm(event.comm, sizeof(event.comm));

    // Store state in hash map keyed by TID
    bpf_map_update_elem(&values, &tid, &event, BPF_ANY);
    return 0;
}

static int probe_exit(void *ctx, int ret)
{
    __u32 tid = (u32)bpf_get_current_pid_tgid();

    // Retrieve stored state
    struct event *eventp = bpf_map_lookup_elem(&values, &tid);
    if (!eventp)
        return 0;

    // Add return value to event
    eventp->ret = ret;
    bpf_printk("PID %d sent signal %d to PID %d, ret = %d",
               eventp->pid, eventp->sig, eventp->tpid, ret);

    // Clean up
    bpf_map_delete_elem(&values, &tid);
    return 0;
}

SEC("tracepoint/syscalls/sys_enter_kill")
int kill_entry(struct trace_event_raw_sys_enter *ctx)
{
    pid_t tpid = (pid_t)ctx->args[0];  // Target PID
    int sig = (int)ctx->args[1];        // Signal number
    return probe_entry(tpid, sig);
}

SEC("tracepoint/syscalls/sys_exit_kill")
int kill_exit(struct trace_event_raw_sys_exit *ctx)
{
    return probe_exit(ctx, ctx->ret);
}
```

**Why use TID (thread ID) as key, not PID?**
- Threads make syscalls independently
- Using TID prevents mixing events from different threads in the same process
- Each thread gets its own entry in the hash map

**The pattern:**
1. On syscall entry: store parameters in map
2. On syscall exit: retrieve from map, add return value
3. Clean up map entry

### Intermediate: Complete Application with Ring Buffers (Lesson 11)

**File:** `src/11-bootstrap/bootstrap.bpf.c`

This is a **complete, production-quality eBPF application** that demonstrates best practices:

**Kernel space (`bootstrap.bpf.c`):**

```c
// Two BPF maps
struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __uint(max_entries, 8192);
    __type(key, pid_t);
    __type(value, u64);  // Timestamp
} exec_start SEC(".maps");

struct {
    __uint(type, BPF_MAP_TYPE_RINGBUF);
    __uint(max_entries, 256 * 1024);
} rb SEC(".maps");

// Global variable (user-space can configure)
const volatile unsigned long long min_duration_ns = 0;

// Track process execution
SEC("tp/sched/sched_process_exec")
int handle_exec(struct trace_event_raw_sched_process_exec *ctx)
{
    pid_t pid = bpf_get_current_pid_tgid() >> 32;
    u64 ts = bpf_ktime_get_ns();

    // Store start time
    bpf_map_update_elem(&exec_start, &pid, &ts, BPF_ANY);

    // If not filtering, send exec event to user-space
    if (!min_duration_ns) {
        struct event *e = bpf_ringbuf_reserve(&rb, sizeof(*e), 0);
        if (e) {
            e->exit_event = false;
            e->pid = pid;
            e->ppid = BPF_CORE_READ(task, real_parent, tgid);
            bpf_get_current_comm(&e->comm, sizeof(e->comm));
            // ... fill filename ...
            bpf_ringbuf_submit(e, 0);
        }
    }
    return 0;
}

// Track process exit
SEC("tp/sched/sched_process_exit")
int handle_exit(struct trace_event_raw_sched_process_template *ctx)
{
    u64 id = bpf_get_current_pid_tgid();
    pid_t pid = id >> 32;
    pid_t tid = (u32)id;

    // Ignore thread exits (only track process exits)
    if (pid != tid)
        return 0;

    // Calculate process lifetime
    u64 *start_ts = bpf_map_lookup_elem(&exec_start, &pid);
    u64 duration_ns = 0;
    if (start_ts)
        duration_ns = bpf_ktime_get_ns() - *start_ts;
    bpf_map_delete_elem(&exec_start, &pid);

    // Filter by minimum duration
    if (min_duration_ns && duration_ns < min_duration_ns)
        return 0;

    // Send exit event to user-space
    struct event *e = bpf_ringbuf_reserve(&rb, sizeof(*e), 0);
    if (e) {
        e->exit_event = true;
        e->duration_ns = duration_ns;
        e->pid = pid;
        e->exit_code = (BPF_CORE_READ(task, exit_code) >> 8) & 0xff;
        // ... fill more fields ...
        bpf_ringbuf_submit(e, 0);
    }
    return 0;
}
```

**User space (`bootstrap.c`):**

```c
int main(int argc, char **argv)
{
    struct bootstrap_bpf *skel;
    struct ring_buffer *rb;

    // Parse command line
    argp_parse(&argp, argc, argv, 0, NULL, NULL);

    // Open BPF skeleton
    skel = bootstrap_bpf__open();
    if (!skel) {
        fprintf(stderr, "Failed to open BPF skeleton\n");
        return 1;
    }

    // Configure BPF program (set global variable)
    skel->rodata->min_duration_ns = env.min_duration_ms * 1000000ULL;

    // Load and verify
    if (bootstrap_bpf__load(skel)) {
        fprintf(stderr, "Failed to load BPF skeleton\n");
        goto cleanup;
    }

    // Attach to tracepoints
    if (bootstrap_bpf__attach(skel)) {
        fprintf(stderr, "Failed to attach BPF skeleton\n");
        goto cleanup;
    }

    // Set up ring buffer consumer
    rb = ring_buffer__new(bpf_map__fd(skel->maps.rb), handle_event, NULL, NULL);

    // Poll for events
    printf("%-8s %-5s %-16s %-7s %-7s %s\n",
           "TIME", "EVENT", "COMM", "PID", "PPID", "FILENAME/EXIT CODE");
    while (!exiting) {
        ring_buffer__poll(rb, 100);  // 100ms timeout
    }

cleanup:
    ring_buffer__free(rb);
    bootstrap_bpf__destroy(skel);
    return 0;
}

static int handle_event(void *ctx, void *data, size_t data_sz)
{
    const struct event *e = data;
    struct tm *tm;
    char ts[32];
    time_t t;

    time(&t);
    tm = localtime(&t);
    strftime(ts, sizeof(ts), "%H:%M:%S", tm);

    if (e->exit_event) {
        printf("%-8s %-5s %-16s %-7d %-7d [%u]",
               ts, "EXIT", e->comm, e->pid, e->ppid, e->exit_code);
        if (e->duration_ns)
            printf(" (%llums)", e->duration_ns / 1000000);
        printf("\n");
    } else {
        printf("%-8s %-5s %-16s %-7d %-7d %s\n",
               ts, "EXEC", e->comm, e->pid, e->ppid, e->filename);
    }
    return 0;
}
```

**What this demonstrates:**
1. **Hash map** to track process start times
2. **Ring buffer** for efficient event streaming to user-space
3. **Global variables** (rodata) for user-space configuration
4. **CO-RE** for portable kernel struct access
5. **Skeleton** for clean user-space integration
6. **Event filtering** in kernel space (performance optimization)

**Build and run:**
```bash
cd src/11-bootstrap
make
sudo ./bootstrap -d 100  # Show processes that lived >100ms
```

**Output:**
```
TIME     EVENT COMM             PID     PPID    FILENAME/EXIT CODE
14:23:45 EXEC  bash             12345   1234    /usr/bin/bash
14:23:46 EXEC  ls               12346   12345   /usr/bin/ls
14:23:46 EXIT  ls               12346   12345   [0] (125ms)
```

### Advanced: XDP High-Speed Packet Processing (Lesson 21)

**File:** `src/21-xdp/xdp.bpf.c`

```c
/// @ifindex 1        // Network interface index
/// @flags 0          // XDP flags
/// @xdpopts {"old_prog_fd":0}
SEC("xdp")
int xdp_pass(struct xdp_md *ctx) {
    // Direct access to packet data (no sk_buff allocation!)
    void *data = (void *)(long)ctx->data;
    void *data_end = (void *)(long)ctx->data_end;
    int pkt_sz = data_end - data;

    bpf_printk("packet size is %d", pkt_sz);

    // XDP verdict:
    return XDP_PASS;    // Pass to kernel stack
    // return XDP_DROP; // Drop packet (fastest DDoS mitigation)
    // return XDP_TX;   // Bounce back out same NIC
    // return XDP_REDIRECT; // Send to another NIC
}

char __license[] SEC("license") = "GPL";
```

**Why XDP is blazingly fast:**
1. **Runs in NIC driver context** - before `sk_buff` allocation
2. **No kernel stack traversal** - bypass netfilter, routing, etc.
3. **Per-CPU processing** - lockless, highly parallel
4. **Early packet dropping** - minimal CPU cycles wasted on attack traffic

**Performance:** 24 million packets/second per CPU core

**Use cases:**
- DDoS mitigation (drop malicious packets)
- Load balancing (redirect to backend servers)
- Packet filtering (firewall at NIC speed)

**Real-world example:** Cloudflare uses XDP to drop DDoS traffic before it impacts their infrastructure.

---

## 7. Advanced Topics

### Custom CPU Schedulers (Lesson 44)

**New in Linux 6.12:** eBPF programs can now implement **custom CPU schedulers**!

```c
SEC("struct_ops/simple_init")
int BPF_PROG(simple_init)
{
    // Initialize scheduler
    return 0;
}

SEC("struct_ops/simple_enqueue")
void BPF_PROG(simple_enqueue, struct task_struct *p, u64 enq_flags)
{
    // Decide which CPU should run this task
    // Custom logic: latency-sensitive tasks get priority
}

SEC("struct_ops/simple_dispatch")
void BPF_PROG(simple_dispatch, s32 cpu, struct task_struct *prev)
{
    // Pick next task to run on this CPU
}
```

**Real-world deployment:**
- Meta runs eBPF schedulers on **over 1 million machines in production**
- scx_layered: workload-aware scheduling (separate CPU pools for different app classes)
- scx_nest: nested scheduling for containerized workloads

**Why eBPF schedulers?**
- Customize for your workload without kernel patches
- Load/unload dynamically
- Experiment safely (fallback to default scheduler on errors)

### GPU Tracing (Lesson 47)

**File:** `src/47-cuda-events/`

You can now trace GPU operations with eBPF:

```c
SEC("uprobe")
int trace_cuda_launch(struct pt_regs *ctx)
{
    // Intercept cudaLaunchKernel()
    const char *kernel_name = (const char *)PT_REGS_PARM1(ctx);
    bpf_printk("GPU kernel launched: %s\n", kernel_name);
    return 0;
}
```

**What you can trace:**
- CUDA kernel launches
- Memory allocations (cudaMalloc)
- Memory transfers (cudaMemcpy)
- GPU driver operations

**Use cases:**
- GPU profiling and optimization
- Resource usage tracking
- Multi-tenant GPU monitoring

### Security Examples (Lessons 24-28)

These examples demonstrate **security applications** (and attack vectors):

**Lesson 24: Hiding processes/files**
- Hook `getdents64` syscall to filter directory listings
- Make processes "invisible" to `ps`, `top`, etc.
- **Educational:** Shows how rootkits work

**Lesson 25: Killing malicious processes**
- Use `bpf_send_signal()` to terminate processes
- Security policy: kill processes that open suspicious files

**Lesson 26: Privilege escalation demo**
- Hook file reads to inject content
- Replace `/etc/passwd` content on-the-fly
- **Educational:** Attack demonstration only

**Lesson 27: Text replacement**
- Transparently modify file content during reads
- Hook `vfs_read` to alter data

**Lesson 28: Detached eBPF programs**
- eBPF programs persist after userspace process exits
- Useful for: long-running monitoring, system persistence

**⚠️ Warning:** These examples are for **educational purposes only**. Using them for malicious purposes is illegal.

---

## 8. Development Frameworks Compared

This repository demonstrates multiple eBPF development frameworks:

### eunomia-bpf (Lessons 1-10)

**Philosophy:** Simplify eBPF development to just kernel-space code

**Workflow:**
```bash
ecc program.bpf.c          # Compile
sudo ecli run package.json # Run
```

**Pros:**
- Easiest to get started
- No user-space code needed for simple tools
- Automatic skeleton generation
- Web-based compilation

**Cons:**
- Less control over user-space behavior
- Not suitable for complex applications
- Smaller ecosystem

**Example:** `src/1-helloworld/`

### libbpf (C) (Lessons 11+)

**Philosophy:** Low-level C library, full control

**Workflow:**
```bash
make                    # Compile everything
sudo ./myprogram        # Run
```

**Pros:**
- Most mature and widely used
- Full control over loading, attaching, data handling
- Best documentation and examples
- Used by production tools (bpftrace, etc.)

**Cons:**
- More boilerplate code
- Requires C programming
- Steeper learning curve

**Example:** `src/11-bootstrap/`

### libbpf-rs (Rust) (Lesson 37)

**Philosophy:** Safe Rust bindings for libbpf

```rust
let mut skel = MyProgramSkelBuilder::default().open()?;
skel.load()?;
skel.attach()?;
// Poll ring buffer, etc.
```

**Pros:**
- Rust memory safety
- Modern API design
- Growing ecosystem

**Cons:**
- Newer, less mature
- Smaller community
- Requires Rust knowledge

**Example:** `src/37-uprobe-rust/`

### Cilium eBPF (Go) (Lesson 31)

**Philosophy:** Pure Go library, no CGo

```go
spec, _ := ebpf.LoadCollectionSpec("program.o")
coll, _ := ebpf.NewCollection(spec)
// Attach programs, read maps
```

**Pros:**
- Native Go (no CGo)
- Clean, idiomatic Go API
- Good for cloud-native applications
- Used by Cilium, Kubernetes projects

**Cons:**
- Go-only (can't use if you need C/Rust)
- Some advanced features lag libbpf

**Example:** `src/31-goroutine/`

### Comparison Table

| Feature | eunomia-bpf | libbpf | libbpf-rs | Cilium eBPF |
|---------|------------|---------|-----------|-------------|
| Language | C kernel only | C | Rust | Go |
| Ease of use | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| Control | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| Maturity | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| Ecosystem | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| Performance | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| Best for | Learning | Production | Rust apps | Cloud/K8s |

---

## Summary: Key Takeaways

### What is eBPF?
A safe, high-performance virtual machine inside the Linux kernel that allows custom programs to run without kernel modifications.

### Why use eBPF?
- **Observability:** Deep system insights without overhead
- **Networking:** Ultra-fast packet processing (XDP)
- **Security:** Runtime policy enforcement
- **Performance:** Profiling and optimization
- **Flexibility:** Dynamic, safe kernel extension

### How does it work?
1. Write kernel-space code in restricted C
2. Compile to eBPF bytecode
3. Kernel verifier checks safety
4. JIT compiler converts to native code
5. Attach to hooks (syscalls, functions, network events)
6. Collect data via maps/ring buffers
7. User-space processes and displays data

### Key technologies:
- **libbpf:** Core library for eBPF programs
- **bpftool:** Skeleton generation and debugging
- **BTF:** Type information for CO-RE
- **CO-RE:** Compile once, run on any kernel
- **vmlinux.h:** Single header with all kernel types

### Learning path in this repository:
1. **Start:** Lessons 0-1 (concepts, hello world)
2. **Basics:** Lessons 2-10 (kprobes, uprobes, tracepoints, maps)
3. **Intermediate:** Lessons 11-21 (complete apps, networking, XDP)
4. **Advanced:** Lessons 22-42 (security, complex apps, load balancers)
5. **Expert:** Lessons 43-49 (schedulers, GPU, experimental features)

### Real-world impact:
- Every Android phone uses eBPF
- Google, Meta, Netflix, Cloudflare deploy at massive scale
- Meta runs eBPF schedulers on 1M+ machines
- XDP enables 24M packets/sec per core

### Next steps:
1. Set up development environment (clang, libelf, zlib)
2. Run the examples in order
3. Modify examples to understand behavior
4. Build your own eBPF tool for your use case
5. Explore advanced topics (XDP, security, schedulers)

### Resources:
- Tutorial repository: https://github.com/eunomia-bpf/bpf-developer-tutorial
- eBPF documentation: https://ebpf.io/
- Kernel eBPF docs: https://docs.ebpf.io/
- libbpf: https://github.com/libbpf/libbpf

---

## Appendix: Quick Reference

### Common eBPF Commands

```bash
# List loaded eBPF programs
sudo bpftool prog list

# Show program details
sudo bpftool prog show id <id>

# Dump program bytecode/JIT code
sudo bpftool prog dump xlated id <id>
sudo bpftool prog dump jited id <id>

# List BPF maps
sudo bpftool map list

# Dump map contents
sudo bpftool map dump id <id>

# View trace output
sudo cat /sys/kernel/debug/tracing/trace_pipe

# Check available tracepoints
sudo ls /sys/kernel/debug/tracing/events/

# Check kernel BTF support
sudo bpftool btf list
```

### Build an Example

```bash
cd src/<example>/
make               # Compile
sudo ./<program>   # Run
# Ctrl+C to stop
```

### Troubleshooting

**Problem:** Compilation fails with "vmlinux.h not found"
```bash
# Solution: Update submodules
git submodule update --init --recursive
```

**Problem:** eBPF program fails verification
```bash
# Solution: Check kernel version (need 4.8+, recommend 5.15+)
uname -r
# Check verbose verifier output
sudo bpftool prog load program.bpf.o /sys/fs/bpf/test 2>&1 | less
```

**Problem:** No output in trace_pipe
```bash
# Solution: Enable tracing
sudo sh -c 'echo 1 > /sys/kernel/debug/tracing/tracing_on'
```

**Problem:** Permission denied
```bash
# Solution: eBPF requires root or CAP_BPF capability
sudo <command>
```

---

**This comprehensive guide was generated to help you understand the eBPF Developer Tutorial repository from the ground up. Start with the examples and build your knowledge progressively. Happy eBPF hacking! 🚀**
