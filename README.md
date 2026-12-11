# alarm-clock-
import sys
import time
from datetime import datetime, timedelta

try:
    import winsound  # Windows only
except ImportError:
    winsound = None


def parse_time(text):
    """Parse 'HH:MM' (24h) or 'H:MM AM/PM' into a datetime for the next occurrence."""
    text = text.strip().upper()
    for fmt in ("%H:%M", "%I:%M %p", "%I:%M%p", "%I %p"):
        try:
            t = datetime.strptime(text, fmt).time()
            break
        except ValueError:
            continue
    else:
        return None

    now = datetime.now()
    target = now.replace(hour=t.hour, minute=t.minute, second=0, microsecond=0)
    if target <= now:
        target += timedelta(days=1)  # time already passed today -> tomorrow
    return target


def beep():
    if winsound:
        winsound.Beep(1000, 400)
    else:
        sys.stdout.write("\a")
        sys.stdout.flush()


def ring(label, snooze_minutes):
    print(f"\n*** ALARM: {label} ***")
    print("Press Ctrl+C to stop.")
    try:
        while True:
            beep()
            time.sleep(0.6)
    except KeyboardInterrupt:
        pass

    choice = input(f"\nSnooze for {snooze_minutes} min? (y/n): ").strip().lower()
    return choice == "y"


def main():
    print("=== Alarm Clock ===")
    while True:
        target = parse_time(input("Set alarm time (e.g. 06:30 or 6:30 PM): "))
        if target:
            break
        print("Couldn't read that time. Try again.")

    label = input("Label (optional): ").strip() or "Wake up!"
    snooze_minutes = 5

    print(f"\nAlarm set for {target.strftime('%A, %d %b %Y at %I:%M %p')}")
    print("Waiting... (Ctrl+C to cancel)\n")

    try:
        while True:
            remaining = target - datetime.now()
            if remaining.total_seconds() <= 0:
                if ring(label, snooze_minutes):
                    target = datetime.now() + timedelta(minutes=snooze_minutes)
                    print(f"Snoozed until {target.strftime('%I:%M:%S %p')}")
                    continue
                print("Alarm dismissed.")
                break

            hours, rem = divmod(int(remaining.total_seconds()), 3600)
            mins, secs = divmod(rem, 60)
            now_str = datetime.now().strftime("%I:%M:%S %p")
            sys.stdout.write(
                f"\rNow: {now_str} | Time left: {hours:02d}:{mins:02d}:{secs:02d}   "
            )
            sys.stdout.flush()
            time.sleep(1)
    except KeyboardInterrupt:
        print("\nAlarm cancelled.")


if __name__ == "__main__":
    main()
