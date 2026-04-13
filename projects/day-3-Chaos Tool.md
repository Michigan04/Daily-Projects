
*   Goal: Create a "Chaos Tool" in Python.
    *   Definition of "Chaos Tool": In software engineering, this usually refers to *Chaos Engineering* (intentionally introducing failure to test system resilience).
    *   Requirements: Simple, working, include README, and `requirements.txt`.

    *   Since I don't have access to the user's actual production cluster (Kubernetes, AWS, etc.), the tool should be a *simulated* chaos agent that can run on a local machine or a target server to test basic resilience.
    *   *Features to include:*
        *   CPU stress (spike CPU usage).
        *   Memory stress (allocate large blocks of RAM).
        *   Network latency/packet loss simulation (via system commands if possible, or simple sleep/delay).
        *   Random process termination (simulating a crash).

    *   *Language:* Python.
    *   *Libraries:* `psutil` (for system monitoring/stress), `os`, `random`, `time`, `multiprocessing` (for CPU stress).

    *   *Class Structure:* `ChaosTool` class.
    *   *Method: `cpu_stress`* -> Use a loop with `multiprocessing` to max out cores.
    *   *Method: `mem_stress`* -> Use a list to store bytes.
    *   *Method: `kill_random_process`* -> Use `psutil` to find non-critical processes and kill them.
    *   *Method: `network_latency`* -> This is hard to do purely in Python without root/sudo access to `tc` (traffic control). I'll implement a "Simulated Delay" or provide a command wrapper for `tc` (on Linux).

    *   *Project Structure:*
        *   `chaos_tool.py` (Main logic)
        *   `requirements.txt` (Dependencies)
        *   `README.md` (Instructions)

    *   *Warning:* I must include a huge warning that this tool is designed to crash things and should *never* be run on production without extreme caution.

    *   *CPU:* `while True: pass` in multiple processes.
    *   *RAM:* `bytearray(size_in_mb * 1024 * 1024)`.
    *   *Process Kill:* List processes, filter out system pids, pick one randomly.
Since "Chaos Tool" in a software context usually refers to **Chaos Engineering** (intentionally introducing failures to test the resilience of a system), I have built a lightweight Python tool that can simulate system stress.

### ⚠️ WARNING
**This tool is designed to disrupt system stability.** 
- **DO NOT** run this on a production server.
- **DO NOT** run this on a machine where you have unsaved work.
- Use this only in isolated development or staging environments.

---

### 1. Project Structure
```text
chaos_tool/
├── chaos_tool.py
├── requirements.txt
└── README.md
```

---

### 2. The Code (`chaos_tool.py`)

```python
import os
import time
import random
import multiprocessing
import psutil
import argparse
from datetime import datetime

class ChaosTool:
    def __init__(self):
        print(f"[{datetime.now()}] Chaos Tool Initialized. Ready to cause mayhem.")

    def cpu_stress(self, duration=10):
        """Spikes CPU usage by running infinite loops across all cores."""
        print(f"[*] Starting CPU stress for {duration} seconds...")
        
        def burn():
            end_time = time.time() + duration
            while time.time() < end_time:
                _ = 100 * 100

        processes = []
        cores = multiprocessing.cpu_count()
        for _ in range(cores):
            p = multiprocessing.Process(target=burn)
            p.start()
            processes.append(p)

        for p in processes:
            p.join()
        print("[+] CPU stress complete.")

    def mem_stress(self, amount_mb=500, duration=10):
        """Consumes a specified amount of RAM for a set duration."""
        print(f"[*] Attempting to allocate {amount_mb}MB of RAM for {duration}s...")
        try:
            # Allocate memory by creating a large bytearray
            dummy_data = bytearray(amount_mb * 1024 * 1024)
            time.sleep(duration)
            del dummy_data
            print("[+] Memory stress complete.")
        except MemoryError:
            print("[!] Error: Not enough RAM available to satisfy the request.")

    def kill_random_process(self):
        """Finds a random non-system process and terminates it."""
        print("[*] Searching for a victim process...")
        processes = []
        for proc in psutil.process_iter(['pid', 'name']):
            try:
                # Avoid killing the chaos tool itself or critical system processes
                if proc.info['pid'] != os.getpid() and proc.info['name'] not in ['systemd', 'launchd', 'kernel_task']:
                    processes.append(proc)
            except (psutil.NoSuchProcess, psutil.AccessDenied):
                continue

        if not processes:
            print("[!] No suitable processes found to kill.")
            return

        victim = random.choice(processes)
        try:
            print(f"[*] Terminating Process: {victim.info['name']} (PID: {victim.info['pid']})")
            victim.terminate()
            print("[+] Process terminated successfully.")
        except psutil.AccessDenied:
            print("[!] Permission denied: Could not kill that process.")
        except Exception as e:
            print(f"[!] Failed to kill process: {e}")

def main():
    parser = argparse.ArgumentParser(description="Simple Chaos Engineering Tool")
    parser.add_argument("--cpu", action="store_true", help="Stress the CPU")
    parser.add_argument("--mem", type=int, help="Stress RAM (provide MB amount)")
    parser.add_argument("--kill", action="store_true", help="Kill a random process")
    parser.add_argument("--all", action="store_true", help="Run all chaos experiments")

    args = parser.parse_args()
    chaos = ChaosTool()

    if args.cpu or args.all:
        chaos.cpu_stress()
    
    if args.mem or args.all:
        # Default to 500MB if --mem is flag without value or --all is used
        mem_val = args.mem if args.mem else 500
        chaos.mem_stress(amount_mb=mem_val)

    if args.kill or args.all:
        chaos.kill_random_process()

    if not any(vars(args).values()):
        parser.print_help()

if __name__ == "__main__":
    main()
```

---

### 3. Requirements (`requirements.txt`)

```text
psutil==5.9.5
```

---

### 4. Documentation (`README.md`)

```markdown
# 🌪️ Chaos Tool

A simple Python-based Chaos Engineering utility designed to test system resilience by simulating resource exhaustion and unexpected process failures.

## ⚠️ Disclaimer
**USE AT YOUR OWN RISK.** This tool is intended for educational purposes and testing in isolated environments. Running this on production systems can lead to data loss, system crashes, and downtime.

## Features
- **CPU Stress**: Spikes CPU usage to 100% across all available cores.
- **Memory Stress**: Allocates a specified amount of RAM to test Out-Of-Memory (OOM) handling.
- **Process Killer**: Randomly selects and terminates a non-critical running process to simulate service crashes.

## Installation

1. Clone or download this repository.
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the tool using the command line with the following flags:

### 1. Stress the CPU
```bash
python chaos_tool.py --cpu
```

### 2. Stress the Memory (e.g., 1GB)
```bash
python chaos_tool.py --mem 1024
```

### 3. Kill a random process
*Note: May require sudo/Administrator privileges to kill processes owned by other users.*
```bash
python chaos_tool.py --kill
```

### 4. Full Chaos Mode (Runs all of the above)
```bash
python chaos_tool.py --all
```

## How it works
- **CPU**: Uses the `multiprocessing` module to spawn a worker for every CPU core, running a tight mathematical loop.
- **RAM**: Creates a large `bytearray` in memory, forcing the OS to allocate physical RAM.
- **Kill**: Uses `psutil` to iterate through the process table and sends a `SIGTERM` to a randomly selected PID.
```

### How to run it:
1. Save the files as listed above.
2. Run `pip install -r requirements.txt`.
3. Run `python chaos_tool.py --all` to see it in action.