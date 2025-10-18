import re
import tkinter as tk
from tkinter import messagebox
import requests

# --- CONFIGURE AQUI: cole sua Discord Webhook URL ---
WEBHOOK_URL = "https://discord.com/api/webhooks/SEU_WEBHOOK_AQUI"
# -----------------------------------------------------

URL_PATTERN = re.compile(
    r"^(https?://)?([\w\-]+\.)+[\w\-]+(:\d+)?(/[\w\-./?%&=]*)?$", re.IGNORECASE
)

def is_valid_url(url: str) -> bool:
    if not url:
        return False
    url = url.strip()
    # aceita também formatos curtos (ex: rbx.gg/abcd)
    if url.lower().startswith("rbx.gg/") or url.lower().startswith("rbx.gg"):
        return True
    return bool(URL_PATTERN.match(url))

def send_to_discord(name: str, link: str) -> bool:
    try:
        content_parts = []
        if name:
            content_parts.append(f"Nome: {name}")
        content_parts.append(f"Link: {link}")
        payload = {
            "content": "Novo link recebido:\n" + "\n".join(content_parts)
        }
        resp = requests.post(WEBHOOK_URL, json=payload, timeout=10)
        return resp.status_code >= 200 and resp.status_code < 300
    except Exception as e:
        print("Erro enviando para Discord:", e)
        return False

def on_submit():
    name = entry_name.get().strip()
    link = entry_link.get().strip()
    if not is_valid_url(link):
        messagebox.showerror("URL inválida", "Por favor, insira um link válido.")
        return
    btn_submit.config(state="disabled")
    success = send_to_discord(name, link)
    btn_submit.config(state="normal")
    if success:
        messagebox.showinfo("Enviado", "Link enviado com sucesso para o Discord.")
        entry_link.delete(0, tk.END)
    else:
        messagebox.showerror("Erro", "Não foi possível enviar. Verifique a conexão e a webhook URL.")

# --- GUI ---
root = tk.Tk()
root.title("Enviar link de servidor privado")
root.geometry("420x170")
root.resizable(False, False)

frm = tk.Frame(root, padx=12, pady=12)
frm.pack(fill=tk.BOTH, expand=True)

lbl_name = tk.Label(frm, text="Seu nome (opcional):")
lbl_name.grid(row=0, column=0, sticky="w")
entry_name = tk.Entry(frm, width=50)
entry_name.grid(row=1, column=0, pady=(0,10))

lbl_link = tk.Label(frm, text="Cole o link do servidor privado:")
lbl_link.grid(row=2, column=0, sticky="w")
entry_link = tk.Entry(frm, width=50)
entry_link.grid(row=3, column=0, pady=(0,10))

btn_submit = tk.Button(frm, text="Enviar para Discord", width=20, command=on_submit)
btn_submit.grid(row=4, column=0, pady=(6,0))

root.mainloop()
