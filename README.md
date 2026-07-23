# GUI-python2

import tkinter as tk

def check_score():
    try:
        score = float(score_entry.get())

   if score < 0 or score > 20:
            result_label.config(
                text="Error: Score must be between 0 and 20.",
                fg="red"
            )
        elif score >= 10:
            result_label.config(
                text="Result: Passed!",
                fg="green"
            )
        else:
            result_label.config(
                text="Result: Failed!",
                fg="red"
            )

   except ValueError:
        result_label.config(
            text="Error: Please enter a valid score.",
            fg="red"
        )

window = tk.Tk()
window.title("Colored Score Checker")
window.geometry("400x250")

title_label = tk.Label(window, text="Score Checker", font=("Arial", 16))
title_label.pack(pady=10)

score_label = tk.Label(window, text="Enter score:")
score_label.pack()

score_entry = tk.Entry(window)
score_entry.pack(pady=5)

check_button = tk.Button(window, text="Check", command=check_score)
check_button.pack(pady=5)

result_label = tk.Label(window, text="Result:")
result_label.pack(pady=5)

window.mainloop()
