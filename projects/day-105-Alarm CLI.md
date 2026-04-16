
*   Goal: Create a simple working Python tool for an "Alarm CLI".
    *   Requirements:
        *   Functional Python code.
        *   `README` file.
        *   `requirements.txt` file.
    *   Functionality: Set an alarm via command line, notify the user when time is up.

    *   Input: Time (either relative "in 10 seconds" or absolute "at 14:30"). Let's keep it simple for a "simple tool": Relative time (seconds) or a specific time format. Let's go with a specific time format (`HH:MM`) as it's more typical for an "alarm".
    *   Notification: Sound is a bit tricky across OSs. Printing to the console + a system beep or a desktop notification is better. Let's use `plyer` for cross-platform notifications and `winsound` (Windows) / `os.system` (Mac/Linux) for sound, or just a simple print loop.
    *   Library choice:
        *   `datetime` (built-in) for time calculations.
        *   `time` (built-in) for sleeping.
        *   `argparse` (built-in) for CLI arguments.
        *   `plyer` for desktop notifications.

    *   *Argument Parsing:* Use `argparse`. Need an argument like `--time` (HH:MM) or `-t`.
    *   *Logic:*
        1. Parse input time.
        2. Calculate the delay until that time occurs.
        3. `time.sleep()` until that delay is over.
        4. Trigger notification.

    *   *Step 1: `requirements.txt`* -> `plyer`.
    *   *Step 2: `alarm.py`* ->
        *   Import `argparse`, `time`, `datetime`, `plyer`.
        *   Function `set_alarm(target_time)`:
            *   Validate format.
            *   Calculate seconds until target.
            *   Loop/Sleep.
            *   Call `notification.notify`.
    *   *Step 3: `README.md`* -> Explain how to install, how to run, and example commands.

    *   What if the time entered is already passed today? It should set for tomorrow.
    *   How to handle the beep? `print("\a")` works on some terminals, but `plyer` notification is more reliable visually. Let's stick to `plyer` and a loud print statement.

    *   *File 1: `requirements.txt`*
    *   *File 2: `alarm.py`*
    *   *File 3: `README.md`*
This is a complete, lightweight implementation of an Alarm CLI. I have used the `plyer` library to ensure you get a native desktop notification across Windows, macOS, and Linux.

### 1. `requirements.txt`
```text
plyer==2.2.4
```

### 2. `alarm.py`
```python
import argparse
import time
from datetime import datetime
from plyer import notification

def set_alarm(alarm_time):
    """
    Sets an alarm for a specific time in HH:MM format.
    """
    now = datetime.now()
    try:
        # Parse the input time
        target_time = datetime.strptime(alarm_time, "%H:%M").time()
    except ValueError:
        print("❌ Error: Invalid time format. Please use HH:MM (e.g., 14:30).")
        return

    # Create a datetime object for today with the target time
    target_datetime = datetime.combine(now.date(), target_time)

    # If the time has already passed today, set it for tomorrow
    if target_datetime < now:
        print("🕒 Time has already passed today. Setting alarm for tomorrow.")
        # This is a simple way to add 24 hours; for production, use timedelta
        from datetime import timedelta
        target_datetime += timedelta(days=1)

    # Calculate seconds until the alarm goes off
    wait_seconds = (target_datetime - now).total_seconds()
    
    print(f"⏰ Alarm set for {target_datetime.strftime('%Y-%m-%d %H:%M')}")
    print(f"⏳ Sleeping for {int(wait_seconds)} seconds... (Press Ctrl+C to cancel)")

    try:
        time.sleep(wait_seconds)
        
        # Trigger notification
        notification.notify(
            title="⏰ ALARM!",
            message=f"It is now {alarm_time}!",
            app_name="Python Alarm CLI",
            timeout=10
        )
        
        # Terminal sound (System Beep)
        print("\a") 
        print("\n🔔 WAKE UP! The alarm is ringing!")
        
    except KeyboardInterrupt:
        print("\n🛑 Alarm cancelled by user.")

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Simple Python Alarm CLI")
    parser.add_argument(
        "time", 
        help="The time to set the alarm for in 24-hour format (HH:MM), e.g., 07:30 or 22:15"
    )

    args = parser.parse_args()
    set_alarm(args.time)
```

### 3. `README.md`
```markdown
# Alarm CLI ⏰

A simple, lightweight Command Line Interface (CLI) tool written in Python that allows you to set an alarm. When the time is reached, it triggers a native system desktop notification and a terminal alert.

## Features
- 🕒 Set alarms using 24-hour format (`HH:MM`).
- 💻 Cross-platform desktop notifications (Windows, macOS, Linux).
- 📅 Automatic handling for alarms set for the next day if the current time has passed the input time.

## Installation

1. **Clone or download** this repository.
2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the script from your terminal by providing the time in `HH:MM` format:

```bash
python alarm.py HH:MM
```

### Examples:

**Set an alarm for 2:30 PM:**
```bash
python alarm.py 14:30
```

**Set an alarm for 7:00 AM:**
```bash
python alarm.py 07:00
```

## How it works
1. The script takes a time string and converts it into a `datetime` object.
2. It calculates the difference between the current system time and the target time.
3. It puts the process to sleep using `time.sleep()` until the target time is reached.
4. It uses the `plyer` library to send a system-level notification.
```

---

### Quick Start Guide to run it:
1. Save the three blocks of code above into their respective filenames.
2. Open your terminal/command prompt.
3. Run `pip install -r requirements.txt`.
4. Run `python alarm.py 15:30` (replace with a time a few minutes from now to test it).