import queue
import threading
import time
import tkinter as tk
from tkinter import ttk

import pyautogui
from pynput import keyboard


pyautogui.FAILSAFE = True
pyautogui.PAUSE = 0

SCAN_TOP = 0.48
SCAN_BOTTOM = 0.94
DARK_LIMIT = 55
BAR_GRAY_LIMIT = 85
FISH_GRAY_LIMIT = 135
CLICK_INTERVAL = 0.08
SPACE_INTERVAL = 1.5


def _longest_dark_run(pixels, y, x_start, x_end):
    best_start = None
    best_end = None
    run_start = None

    for x in range(x_start, x_end):
        if pixels[x, y] <= DARK_LIMIT:
            if run_start is None:
                run_start = x
        else:
            if run_start is not None and (
                best_start is None or x - run_start > best_end - best_start
            ):
                best_start, best_end = run_start, x
            run_start = None

    if run_start is not None and (
        best_start is None or x_end - run_start > best_end - best_start
    ):
        best_start, best_end = run_start, x_end

    if best_start is None:
        return None
    return best_start, best_end


def find_lane(image):
    gray = image.convert("L")
    pixels = gray.load()
    width, height = gray.size
    x_start, x_end = int(width * 0.04), int(width * 0.96)
    y_start, y_end = int(height * SCAN_TOP), int(height * SCAN_BOTTOM)
    minimum_width = max(140, int(width * 0.18))

    row_runs = {}
    for y in range(y_start, y_end):
        run = _longest_dark_run(pixels, y, x_start, x_end)
        if run is not None and run[1] - run[0] >= minimum_width:
            row_runs[y] = run

    if not row_runs:
        return None

    anchor_y = max(
        row_runs,
        key=lambda y: (
            row_runs[y][1] - row_runs[y][0],
            -abs(y - int(height * 0.72)),
        ),
    )
    lane_left, lane_right = row_runs[anchor_y]
    lane_width = lane_right - lane_left
    dark_rows = []
    for y in range(y_start, y_end):
        dark_count = sum(
            pixels[x, y] <= DARK_LIMIT for x in range(lane_left, lane_right)
        )
        if dark_count >= lane_width * 0.45:
            dark_rows.append(y)

    lane_top = anchor_y
    lane_bottom = anchor_y + 1
    while lane_top - 1 in dark_rows:
        lane_top -= 1
    while lane_bottom in dark_rows:
        lane_bottom += 1

    if lane_bottom - lane_top < 8:
        return None
    return pixels, lane_left, lane_right, lane_top, lane_bottom


def _runs(values, qualifies):
    result = []
    start = None
    for index, value in enumerate(values):
        if qualifies(value):
            if start is None:
                start = index
        elif start is not None:
            result.append((start, index))
            start = None
    if start is not None:
        result.append((start, len(values)))
    return result


def detect_positions(image):
    lane = find_lane(image)
    if lane is None:
        return None

    pixels, left, right, top, bottom = lane
    lane_height = bottom - top
    inner_top, inner_bottom = top + 1, bottom - 1
    if inner_bottom <= inner_top:
        return None
    sample_height = inner_bottom - inner_top
    xs = list(range(left, right))

    gray_counts = [
        sum(
            BAR_GRAY_LIMIT <= pixels[x, y] < 250
            for y in range(inner_top, inner_bottom)
        )
        for x in xs
    ]
    bar_runs = _runs(
        gray_counts,
        lambda count: count >= sample_height * 0.65,
    )
    minimum_bar_width = max(4, int(lane_height * 0.45))
    bar_runs = [
        run for run in bar_runs if run[1] - run[0] >= minimum_bar_width
    ]
    if not bar_runs:
        return None
    bar_start, bar_end = max(bar_runs, key=lambda run: run[1] - run[0])
    bar_left = left + bar_start
    bar_right = left + bar_end

    fish_counts = [
        sum(
            pixels[x, y] >= FISH_GRAY_LIMIT
            for y in range(inner_top, inner_bottom)
        )
        for x in xs
    ]
    fish_runs = _runs(
        fish_counts,
        lambda count: sample_height * 0.08 <= count < sample_height * 0.65,
    )
    fish_runs = [
        run
        for run in fish_runs
        if 2 <= run[1] - run[0] <= max(6, int(lane_height * 1.6))
    ]
    if not fish_runs:
        return None

    fish_start, fish_end = max(
        fish_runs,
        key=lambda run: sum(fish_counts[run[0] : run[1]]),
    )
    fish_x = left + (fish_start + fish_end) // 2
    return fish_x, bar_left, bar_right


running = threading.Event()
shutdown = threading.Event()
ui_events = queue.SimpleQueue()


def run_macro():
    first_start = True
    while not shutdown.is_set():
        if not running.wait(timeout=0.1):
            continue

        if first_start:
            startup_deadline = time.monotonic() + 3
            while running.is_set() and not shutdown.is_set():
                remaining = startup_deadline - time.monotonic()
                if remaining <= 0:
                    break
                shutdown.wait(min(remaining, 0.1))
            if not running.is_set() or shutdown.is_set():
                continue
            first_start = False

        next_space_press = time.monotonic() + SPACE_INTERVAL
        last_status = 0.0
        while running.is_set() and not shutdown.is_set():
            now = time.monotonic()
            if now >= next_space_press:
                pyautogui.press("space")
                next_space_press = now + SPACE_INTERVAL

            positions = detect_positions(pyautogui.screenshot())
            if not running.is_set():
                break
            if positions is None:
                now = time.monotonic()
                if now - last_status >= 1:
                    print("Fish/bar not confidently detected; waiting without clicking.")
                    last_status = now
            else:
                fish_x, bar_left, bar_right = positions
                if fish_x > bar_right:
                    pyautogui.click(button="right")
            shutdown.wait(CLICK_INTERVAL)


root = tk.Tk()
root.title("Fishing Macro")
root.resizable(False, False)

status = tk.StringVar(value="Macro: OFF")
frame = ttk.Frame(root, padding=12)
frame.pack()
ttk.Label(frame, text="Fishing Macro").pack(anchor="w")
ttk.Label(frame, textvariable=status).pack(anchor="w", pady=(6, 2))
ttk.Label(frame, text="Press Z to toggle the macro.").pack(anchor="w")

buttons = ttk.Frame(frame)
buttons.pack(fill="x", pady=(10, 0))


def start_macro():
    running.set()
    status.set("Macro: ON")


def stop_macro():
    running.clear()
    status.set("Macro: OFF")


def toggle_macro():
    if running.is_set():
        stop_macro()
    else:
        start_macro()


ttk.Button(buttons, text="Start", command=start_macro).pack(side="left")
ttk.Button(buttons, text="Stop", command=stop_macro).pack(side="left", padx=6)

z_pressed = False


def on_key_press(key):
    global z_pressed
    if getattr(key, "char", None) and key.char.lower() == "z" and not z_pressed:
        z_pressed = True
        ui_events.put("toggle")


def on_key_release(key):
    global z_pressed
    if getattr(key, "char", None) and key.char.lower() == "z":
        z_pressed = False


def process_ui_events():
    while True:
        try:
            event = ui_events.get_nowait()
        except queue.Empty:
            break
        if event == "toggle":
            toggle_macro()
    root.after(50, process_ui_events)


def close_window():
    stop_macro()
    shutdown.set()
    hotkey_listener.stop()
    root.destroy()


ttk.Button(buttons, text="Exit", command=close_window).pack(side="right")

hotkey_listener = keyboard.Listener(
    on_press=on_key_press,
    on_release=on_key_release,
)
hotkey_listener.start()
threading.Thread(target=run_macro, daemon=True).start()
root.protocol("WM_DELETE_WINDOW", close_window)
root.after(50, process_ui_events)
root.mainloop()
