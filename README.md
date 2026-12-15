# PenghitungBeratBadan
Aplikasi penghitung BMI pakai Python tkinter

import tkinter as tk
from tkinter import ttk, messagebox


def hitung_bmi(berat, tinggi_cm):
    tinggi_m = tinggi_cm / 100
    return berat / (tinggi_m ** 2)


def kategori_bmi(bmi):
    # Kategori Asia-Pasifik (umum dipakai di Indonesia)
    if bmi < 18.5:
        return "Kurus (underweight)"
    elif bmi < 23:
        return "Normal"
    elif bmi < 25:
        return "Kelebihan berat badan (overweight)"
    elif bmi < 30:
        return "Obesitas I"
    return "Obesitas II"


def berat_ideal(tinggi_cm):
    # Rentang berat sehat berdasarkan BMI 18.5 - 22.9
    tinggi_m = tinggi_cm / 100
    return 18.5 * tinggi_m ** 2, 22.9 * tinggi_m ** 2


def berat_broca(tinggi_cm, gender):
    # Rumus Broca (dimodifikasi)
    if gender == "Laki-laki":
        return (tinggi_cm - 100) * 0.9
    return (tinggi_cm - 100) * 0.85


def proses():
    try:
        berat = float(entry_berat.get().replace(",", "."))
        tinggi = float(entry_tinggi.get().replace(",", "."))
        if berat <= 0 or tinggi <= 0:
            raise ValueError
    except ValueError:
        messagebox.showerror("Input salah", "Isi berat dan tinggi dengan angka yang valid.")
        return

    bmi = hitung_bmi(berat, tinggi)
    kategori = kategori_bmi(bmi)
    min_b, max_b = berat_ideal(tinggi)
    broca = berat_broca(tinggi, gender_var.get())

    if berat > max_b:
        saran = f"Kelebihan sekitar {berat - max_b:.1f} kg dari batas atas sehat."
    elif berat < min_b:
        saran = f"Kurang sekitar {min_b - berat:.1f} kg dari batas bawah sehat."
    else:
        saran = "Berat badan kamu sudah di rentang sehat."

    hasil_bmi.config(text=f"BMI: {bmi:.1f}")
    hasil_kategori.config(text=f"Kategori: {kategori}")
    hasil_ideal.config(text=f"Rentang berat sehat: {min_b:.1f} - {max_b:.1f} kg")
    hasil_broca.config(text=f"Berat ideal (Broca): {broca:.1f} kg")
    hasil_saran.config(text=saran)


def reset():
    entry_berat.delete(0, tk.END)
    entry_tinggi.delete(0, tk.END)
    for lbl in (hasil_bmi, hasil_kategori, hasil_ideal, hasil_broca, hasil_saran):
        lbl.config(text="")
    entry_berat.focus()


root = tk.Tk()
root.title("Penghitung Berat Badan")
root.geometry("380x420")
root.resizable(False, False)

frame = ttk.Frame(root, padding=20)
frame.pack(fill="both", expand=True)

ttk.Label(frame, text="Penghitung Berat Badan", font=("Segoe UI", 15, "bold")).grid(
    row=0, column=0, columnspan=2, pady=(0, 15))

ttk.Label(frame, text="Berat (kg)").grid(row=1, column=0, sticky="w", pady=4)
entry_berat = ttk.Entry(frame, width=18)
entry_berat.grid(row=1, column=1, pady=4)

ttk.Label(frame, text="Tinggi (cm)").grid(row=2, column=0, sticky="w", pady=4)
entry_tinggi = ttk.Entry(frame, width=18)
entry_tinggi.grid(row=2, column=1, pady=4)

ttk.Label(frame, text="Jenis kelamin").grid(row=3, column=0, sticky="w", pady=4)
gender_var = tk.StringVar(value="Laki-laki")
ttk.Combobox(frame, textvariable=gender_var, values=["Laki-laki", "Perempuan"],
             state="readonly", width=15).grid(row=3, column=1, pady=4)

tombol = ttk.Frame(frame)
tombol.grid(row=4, column=0, columnspan=2, pady=15)
ttk.Button(tombol, text="Hitung", command=proses).pack(side="left", padx=5)
ttk.Button(tombol, text="Reset", command=reset).pack(side="left", padx=5)

hasil_bmi = ttk.Label(frame, font=("Segoe UI", 12, "bold"))
hasil_bmi.grid(row=5, column=0, columnspan=2, sticky="w", pady=2)
hasil_kategori = ttk.Label(frame)
hasil_kategori.grid(row=6, column=0, columnspan=2, sticky="w", pady=2)
hasil_ideal = ttk.Label(frame)
hasil_ideal.grid(row=7, column=0, columnspan=2, sticky="w", pady=2)
hasil_broca = ttk.Label(frame)
hasil_broca.grid(row=8, column=0, columnspan=2, sticky="w", pady=2)
hasil_saran = ttk.Label(frame, wraplength=330, foreground="#1a6fb0")
hasil_saran.grid(row=9, column=0, columnspan=2, sticky="w", pady=8)

root.bind("<Return>", lambda e: proses())
entry_berat.focus()
root.mainloop()
