# Simple-Console-Calculator
import tkinter as tk
from tkinter import messagebox
def calculate():
    try:
        a = float(entry_num1.get())
        b = float(entry_num2.get())
        op = operation.get()

        if op == '+':
            result = a + b
        elif op == '-':
            result = a - b
        elif op == '*':
            result = a * b
        elif op == '/':
            if b != 0:
                result = a / b
            else:
                messagebox.showerror("Lỗi", "Chia cho 0!")
                return
        else:
            messagebox.showerror("Lỗi", "Phép toán không hợp lệ!")
            return

        label_result.config(text="Kết quả: " + str(round(result, 2)))
    except ValueError:
        messagebox.showerror("Lỗi", "Vui lòng nhập số hợp lệ!")


root = tk.Tk()
root.title("Máy tính bỏ túi")
root.geometry("300x200")
tk.Label(root, text="Số thứ nhất:").pack()
entry_num1 = tk.Entry(root)
entry_num1.pack()


tk.Label(root, text="Số thứ hai:").pack()
entry_num2 = tk.Entry(root)
entry_num2.pack()


tk.Label(root, text="Phép toán (+, -, *, /):").pack()
operation = tk.Entry(root)
operation.pack()


tk.Button(root, text="Tính", command=calculate).pack(pady=10)


label_result = tk.Label(root, text="Kết quả: ")
label_result.pack()
