# Calculator-using-python
import tkinter as tk
from ai_brain import ai_think

# Window
root = tk.Tk()
root.title("AI Smart Calculator")
root.geometry("400x550")
root.configure(bg="#1e1e1e")
history = []

# Display
display = tk.Entry(
    root,
    font=("Arial", 28),
    bd=10,
    relief=tk.FLAT,
    justify="right"
)
display.pack(fill="both", padx=10, pady=20, ipady=10)


# Button functions
def click(value):
    display.insert(tk.END, value)


def calculate():
    question = display.get()

    result = ai_think(question)

    history.append(question + " = " + str(result))

    display.delete(0, tk.END)
    display.insert(0, result)
def clear():
    display.delete(0, tk.END)
def clear():
    display.delete(0, tk.END)


def show_history():
    history_window = tk.Toplevel(root)
    history_window.title("Calculation History")
    history_window.geometry("350x400")

    history_text = tk.Text(
        history_window,
        font=("Arial", 14)
    )
    history_text.pack(fill="both", expand=True)

    for item in history:
        history_text.insert(tk.END, item + "\n")

# Buttons
button_frame = tk.Frame(root, bg="#1e1e1e")
button_frame.pack()

buttons = [
    ("7", 0, 0), ("8", 0, 1), ("9", 0, 2), ("/", 0, 3),
    ("4", 1, 0), ("5", 1, 1), ("6", 1, 2), ("*", 1, 3),
    ("1", 2, 0), ("2", 2, 1), ("3", 2, 2), ("-", 2, 3),
    ("0", 3, 0), (".", 3, 1), ("+", 3, 2), ("=", 3, 3)
]

for text, row, col in buttons:
    if text == "=":
        btn = tk.Button(
            button_frame,
            text=text,
            font=("Arial", 20),
            width=5,
            height=2,
            command=calculate
        )
    else:
        btn = tk.Button(
            button_frame,
            text=text,
            font=("Arial", 20),
            width=5,
            height=2,
            command=lambda x=text: click(x)
        )

    btn.grid(row=row, column=col, padx=5, pady=5)


# Clear Button
clear_button = tk.Button(
    root,
    text="CLEAR",
    font=("Arial", 18),
    width=20,
    height=2,
    command=clear
)

clear_button.pack(pady=20)
history_button = tk.Button(
    root,
    text="HISTORY",
    font=("Arial", 18),
    width=20,
    height=2,
    command=show_history
)

history_button.pack(pady=5)


root.mainloop()
