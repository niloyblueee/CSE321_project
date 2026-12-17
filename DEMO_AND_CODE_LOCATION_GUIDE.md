# CSE321 Project — Step-by-Step Demo & Code Location Guide

This guide tells you **exactly how to boot xv6, demonstrate all 29 test cases**, and **where to open every piece of implementation code** when the faculty asks to inspect it during your viva.

---

## Part 1: How to Run the Code (Step-by-Step)

### Option A: Run Directly in Your Existing Project Folder
1. Open **Windows PowerShell** or **Windows Terminal** and enter **WSL2 Ubuntu**:
   ```powershell
   wsl
   ```
2. Navigate to the `xv6-riscv` folder inside your project:
   ```bash
   cd "/mnt/d/Study/cse321/project/CSE321_project/xv6-riscv"
   ```
3. Clean old build files and boot xv6 in QEMU:
   ```bash
   make clean
   make qemu
   ```
4. Wait a few seconds until you see the xv6 shell prompt:
   ```text
   xv6 kernel is booting

   init: starting sh
   $ 
   ```
5. You are now inside the **xv6 OS**! Run the test commands from **Part 2** below.
6. **To exit QEMU** when finished:
   - Press **`Ctrl + A`**
   - **Release** both keys
   - Press **`X`**

---

### Option B: Run by Applying Your Patch to a Clean Repository (If Faculty/Teammates Test From Scratch)
1. In WSL2 Ubuntu, clone a clean `xv6-riscv` copy:
   ```bash
   git clone -c core.autocrlf=false https://github.com/mit-pdos/xv6-riscv.git xv6-clean
   cd xv6-clean
   ```
2. Verify it is clean, check the patch, and apply it:
   ```bash
   git status
   git apply --check "/mnt/d/Study/cse321/project/CSE321_project/Project_Sec 18_Group 2.patch"
   git apply "/mnt/d/Study/cse321/project/CSE321_project/Project_Sec 18_Group 2.patch"
   ```
3. Compile and boot:
   ```bash
   make clean
   make qemu
   ```

---

## Part 2: Step-by-Step Demonstration of All 29 Test Cases

Type these commands inside the **`$` prompt** of xv6 in the order below.

### Group 1: Baseline Existing Calls (Test Cases 1–2)
| Test | Command to Type | What to Point Out to Faculty |
| :--- | :--- | :--- |
| **TC 1** | `ps` | Shows `init` (PID 1), `sh` (PID 2), and `ps` itself (`run`). |
| **TC 2** | `sleep 10` | Shell pauses briefly for 10 timer ticks, then returns `$` with no error. |

### Group 2: `psinfo <pid>` (Test Cases 3–7)
| Test | Command to Type | Expected Output / Behaviour |
| :--- | :--- | :--- |
| **TC 3** | `psinfo 1` | Displays PID `1`, Name `init`, State `SLEEPING`, Memory Size (`16384 bytes`). |
| **TC 4** | `psinfo 2` | Displays PID `2` (`sh` — verify shell PID from `ps` first). |
| **TC 5** | `psinfo 9999` | `Error: Process not found.` |
| **TC 6** | `psinfo -1` | `Error: Invalid PID.` (nonpositive PID rejected). |
| **TC 7** | `psinfo` | `Usage: psinfo <pid>` (no syscall invoked with missing arg). |

### Group 3: `psfilter <state>` (Test Cases 8–13)
| Test | Command to Type | Expected Output / Behaviour |
| :--- | :--- | :--- |
| **TC 8** | `psfilter 2` | Lists all `SLEEPING` processes (`init`, `sh`) and `Total matching processes: 2`. |
| **TC 9** | `psfilter 4` | Lists `RUNNING` process (`psfilter` itself) and `Total matching processes: 1`. |
| **TC 10** | `psfilter 5` | `No matching processes found.` and `Total matching processes: 0` (unless zombies exist). |
| **TC 11** | `psfilter 9` | `Error: Invalid process state.` |
| **TC 12** | `psfilter 0` | `Error: Invalid process state.` (`UNUSED` slots are never displayed). |
| **TC 13** | `psfilter` | Prints usage and state legend `1 - USED` through `5 - ZOMBIE`. |

### Group 4: `pscount` & `psstat` (Test Cases 14–15)
| Test | Command to Type | Expected Output / Behaviour |
| :--- | :--- | :--- |
| **TC 14** | `pscount` | `Total allocated processes: 3` (`init`, `sh`, and `pscount` itself; excludes `UNUSED`). |
| **TC 15** | `psstat` | Prints `Total Process Slots : 64`, `Allocated Processes : 3`, all 6 state counts, `UNUSED : 61`. Point out `0+2+0+1+0 = 3` and `3+61 = 64`. |

### Group 5: `pstest <n>` Foreground & Background Monitoring (Test Cases 16–25)
| Test | Command to Type | Expected Output / Behaviour |
| :--- | :--- | :--- |
| **TC 16** | `pstest 1` | Creates 1 child (`sleep(200)`), waits, prints `All child processes have terminated.` |
| **TC 17** | `pstest 3` | Creates 3 children, waits for all 3, prints `All child processes have terminated.` |
| **TC 18–22** | Run in sequence:<br>`pscount`<br>`pstest 3 &`<br>*(wait for 3 `Child created. PID: X` lines, then quickly run)*<br>`ps`<br>`psinfo <X>`<br>`psfilter 2`<br>`pscount`<br>`psstat` | - `pscount` before: `3`<br>- `pstest 3 &` runs in background, creating parent + 3 sleeping children.<br>- `ps`: shows `init`, `sh`, `pstest` parent, 3 `pstest` children, and `ps`.<br>- `psinfo <X>` (use one of the printed child PIDs!): shows `pstest`, `SLEEPING`.<br>- `psfilter 2`: shows `init`, `sh`, `pstest` parent + 3 children (`Total matching processes: 6`).<br>- `pscount`: shows `7`.<br>- `psstat`: shows `Allocated Processes : 7`, `SLEEPING : 6`, `RUNNING : 1`, `UNUSED : 57`.<br>*(Tip: If the 200 ticks finish before you finish typing, just run `pstest 3 &` again!)* |
| **TC 23** | *(Wait for `All child processes have terminated.`)*<br>`ps`<br>`pscount`<br>`psstat` | All 4 `pstest` processes disappear; `pscount` returns to `3`, `psstat` returns to `Allocated : 3`, `UNUSED : 61`. |
| **TC 24** | `psinfo <X>` | Use the **same child PID `<X>`** from TC 19 — now prints `Error: Process not found.` |
| **TC 25** | `pstest 5` | Creates and collects 5 children cleanly. |

### Group 6: Error Handling, Repeated Execution & Stability (Test Cases 26–29)
| Test | Command to Type | Expected Output / Behaviour |
| :--- | :--- | :--- |
| **TC 26** | `pstest 6`<br>`pstest 0` | Both print `Error: Number of children must be between 1 and 5.` |
| **TC 27** | `psinfo abc`<br>`psfilter abc`<br>`pstest abc` | Prints `Error: Invalid PID.`, `Error: Invalid process state.`, `Error: Number of children must be between 1 and 5.` (no crash). |
| **TC 28** | Run twice in a row:<br>`psinfo 1`, `psfilter 2`, `pscount`, `psstat`, `psinfo 1`, `psfilter 2`, `pscount`, `psstat` | Normal output every time — proves no leaked locks, no deadlock, no panic. |
| **TC 29** | `ps`<br>`sleep 10`<br>`echo hello` | Existing commands continue operating normally (`hello`). |

---

## Part 3: Where to Find Every Implementation File (Viva Quick-Lookup)

All implementation files live inside:  
`d:\Study\cse321\project\CSE321_project\xv6-riscv\`

### Quick Lookup: "Faculty asks to see X -> Open File Y"

| When Faculty Asks to Check... | Open This File (Relative to `xv6-riscv/`) | Exact Lines |
| :--- | :--- | :--- |
| **Where `psinfo()` searches a PID & locks `proc[]`** | [kernel/proc.c](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/kernel/proc.c) | Lines **722–752** (`procinfo`) |
| **Where `psfilter()` filters by state 1–5** | [kernel/proc.c](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/kernel/proc.c) | Lines **755–789** (`procfilter`) |
| **Where `pscount()` counts allocated slots** | [kernel/proc.c](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/kernel/proc.c) | Lines **792–805** (`proccount`) |
| **Where `psstat()` counts all 6 states & prints** | [kernel/proc.c](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/kernel/proc.c) | Lines **808–849** (`procstat`) |
| **State enum-to-string helper (`UNUSED`..`ZOMBIE`)** | [kernel/proc.c](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/kernel/proc.c) | Lines **706–719** (`pms_state_name`) |
| **Unmodified `procdump()` (for comparison)** | [kernel/proc.c](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/kernel/proc.c) | Lines **677–703** (`procdump`) |
| **System call handlers (`sys_ps`, `sys_sleep`, `argint`)** | [kernel/sysproc.c](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/kernel/sysproc.c) | Lines **114–159** (`extern`s + `sys_*`) |
| **System call numbers (`SYS_ps`..`SYS_psstat`)** | [kernel/syscall.h](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/kernel/syscall.h) | Lines **24–29** |
| **System call dispatch table (`syscalls[]`)** | [kernel/syscall.c](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/kernel/syscall.c) | Lines **106–111** & **139–144** |
| **User-space C prototypes** | [user/user.h](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/user/user.h) | Lines **28–33** |
| **Syscall assembly stub generator entries** | [user/usys.pl](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/user/usys.pl) | Lines **46–51** |
| **User programs (`UPROGS`) & `CPUS := 1`** | [Makefile](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/Makefile) | Lines **154–160** & **182** |
| **`ps` command** | [user/ps.c](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/user/ps.c) | Whole file |
| **`sleep` command** | [user/sleep.c](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/user/sleep.c) | Whole file |
| **`psinfo` command & PID validation** | [user/psinfo.c](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/user/psinfo.c) | Whole file |
| **`psfilter` command & state validation** | [user/psfilter.c](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/user/psfilter.c) | Whole file |
| **`pscount` command** | [user/pscount.c](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/user/pscount.c) | Whole file |
| **`psstat` command** | [user/psstat.c](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/user/psstat.c) | Whole file |
| **`pstest` command (`fork`, `sleep(200)`, `wait`)** | [user/pstest.c](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/user/pstest.c) | Whole file |

### Reference Files (Unmodified, Good to Open if Asked)
- **`struct proc` & `enum procstate`**: [kernel/proc.h](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/kernel/proc.h) (lines 80–104)
- **`NPROC` definition (`64`)**: [kernel/param.h](file:///d:/Study/cse321/project/CSE321_project/xv6-riscv/kernel/param.h)
- **Final submission patch**: [Project_Sec 18_Group 2.patch](file:///d:/Study/cse321/project/CSE321_project/Project_Sec%2018_Group%202.patch)
