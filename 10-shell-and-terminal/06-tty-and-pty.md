# TTY and PTY

## Overview

The terms TTY (Teletypewriter) and PTY (Pseudo-Teletype) refer to the underlying kernel subsystems that handle character-based input and output between the user and programs. Understanding them bridges the gap between hardware history and modern software architecture.

---

## Why This Matters

When managing servers, understanding the TTY subsystem is essential for troubleshooting broken SSH sessions, managing background jobs, understanding `nohup`, and knowing why some commands refuse to run without a "terminal attached" (e.g., running `docker -it`).

---

## Internal Architecture

### The Hardware Era: TTY
Historically, a TTY was a physical device—a typewriter connected by serial cables to a mainframe. The Linux kernel's TTY driver handled the serial communication, translating voltages into bytes, buffering input, handling backspaces, and converting newlines.

### The Modern Era: PTY (Pseudo-Terminal)
Modern systems don't use physical serial typewriters. Instead, we use software terminal emulators (like GNOME Terminal, SSH, or tmux). Because programs like `bash` or `vim` expect to talk to a TTY driver, Linux provides a software emulation called a Pseudo-Terminal (PTY).

A PTY consists of two connected parts (a master/slave pair):
1. **PTY Master (`/dev/ptmx`)**: The terminal emulator (e.g., SSH daemon or GNOME Terminal) holds the master side. When it receives keyboard input over the network or from the GUI, it writes it to the master.
2. **PTY Slave (`/dev/pts/X`)**: The shell (e.g., bash) is attached to the slave side. It reads from the slave as if it were reading from a physical hardware keyboard. When the shell outputs text, it writes to the slave, which the kernel immediately pipes to the master side for the terminal emulator to display.

---

## Workflow: SSH Connection

```text
Local Machine          Network          Remote Server
┌──────────────┐                       ┌────────────────────────────────────────┐
│ SSH Client   ├──────(Encrypted)──────► SSH Daemon (sshd)                      │
│ (Terminal)   │                       │   │ (PTY Master)                       │
└──────────────┘                       │   ▼                                    │
                                       │ /dev/ptmx (Kernel Multiplexer)         │
                                       │   │ (Kernel TTY Driver logic)          │
                                       │   ▼                                    │
                                       │ /dev/pts/1 (PTY Slave)                 │
                                       │   │                                    │
                                       │   ▼                                    │
                                       │ Bash Shell (Interactive)               │
                                       └────────────────────────────────────────┘
```

---

## The Concept of a "Controlling Terminal"

Every interactive process has a "controlling terminal." If you press `Ctrl+C`, the TTY driver translates that keypress into a `SIGINT` signal and sends it to the foreground process group attached to that terminal.
If a process loses its controlling terminal (e.g., the SSH connection drops), the kernel sends a `SIGHUP` (Signal Hang Up) to the process, which usually causes the process to terminate.

---

## Important Commands / Tools

* **`tty`**: Prints the file name of the terminal connected to standard input (e.g., `/dev/pts/0`).
* **`w`** or **`who`**: Shows who is logged in and which TTY/PTY they are using.
* **`ps aux | grep pts`**: Shows processes associated with specific pseudo-terminals.
* **`stty`**: Changes terminal line settings (e.g., mapping Backspace, setting baud rates).

---

## Practical Examples

**Identifying your terminal:**
```bash
$ tty
/dev/pts/2
```

**Sending a message to another user's terminal:**
If you see a user logged in on `/dev/pts/3`, you can write directly to their screen (if permissions allow):
```bash
echo "Hello from root" > /dev/pts/3
```

**Running a command without a TTY:**
If a script needs to run independent of a terminal (so it survives SSH disconnects), you detach it using `nohup` (No Hang Up) or `setsid`:
```bash
nohup long_running_script.sh &
```

---

## Key Takeaways

* A **TTY** originally meant hardware; now it refers generally to terminal interfaces in the kernel.
* A **PTY** (pseudo-terminal) is a software emulation used by terminal windows, SSH, and multiplexers (tmux/screen).
* Processes die when their controlling terminal disconnects due to a `SIGHUP` signal.
