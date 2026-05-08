import pandas as pd
import customtkinter as ctk
from tkinter import filedialog, messagebox
from tkinterdnd2 import DND_FILES, TkinterDnD

arquivo_entrada = ""
arquivo_saida = ""

def selecionar_arquivo():
    global arquivo_entrada
    arquivo_entrada = filedialog.askopenfilename(
        filetypes=[("Excel files", "*.xlsx")]
    )
    if arquivo_entrada:
        label_arquivo.configure(text=f"Arquivo selecionado:\n{arquivo_entrada}")

def arrastar_arquivo(event):
    global arquivo_entrada

    caminho = event.data

    # remove chaves quando o caminho vem assim: {C:/pasta/arquivo.xlsx}
    if caminho.startswith("{") and caminho.endswith("}"):
        caminho = caminho[1:-1]

    arquivo_entrada = caminho
    label_arquivo.configure(text=f"Arquivo arrastado:\n{arquivo_entrada}")

def salvar_arquivo():
    global arquivo_saida
    arquivo_saida = filedialog.asksaveasfilename(
        defaultextension=".xlsx",
        filetypes=[("Excel files", "*.xlsx")]
    )
    if arquivo_saida:
        label_saida.configure(text=f"Salvar em:\n{arquivo_saida}")

def tratar_telefones(lista):
    vistos = []

    for tel in lista:
        tel = str(tel).strip()

        if tel and tel.lower() != "nan" and tel not in vistos:
            vistos.append(tel)

    # máximo 15 contatos
    vistos = vistos[:15]

    return "NOVA BASE DE DADOS: " + "/".join(vistos)

def processar():
    if not arquivo_entrada:
        messagebox.showerror("Erro", "Selecione ou arraste a base primeiro!")
        return

    if not arquivo_saida:
        messagebox.showerror("Erro", "Escolha onde salvar o arquivo!")
        return

    try:
        df = pd.read_excel(arquivo_entrada)

        df = df.rename(columns={
            "DDDTELEFONE": "TELEFONE",
            "CPF": "CPF",
            "NOME": "NOME"
        })

        colunas_obrigatorias = ["CPF", "NOME", "TELEFONE"]

        for coluna in colunas_obrigatorias:
            if coluna not in df.columns:
                messagebox.showerror(
                    "Erro",
                    f"A coluna obrigatória não foi encontrada: {coluna}"
                )
                return

        agrupado = (
            df.groupby(["CPF", "NOME"])["TELEFONE"]
            .apply(tratar_telefones)
            .reset_index()
        )

        agrupado.to_excel(arquivo_saida, index=False)

        messagebox.showinfo("Sucesso", "Planilha tratada com sucesso!")

    except Exception as erro:
        messagebox.showerror("Erro", f"Ocorreu um erro:\n{erro}")

# ===== INTERFACE =====

app = TkinterDnD.Tk()
app.geometry("600x420")
app.title("ROBO RM2 - Tratador de Base")

ctk.set_appearance_mode("dark")

frame = ctk.CTkFrame(app)
frame.pack(padx=20, pady=20, fill="both", expand=True)

titulo = ctk.CTkLabel(
    frame,
    text="ROBO RM2 - Tratador de Base",
    font=("Arial", 22, "bold")
)
titulo.pack(pady=15)

label_arquivo = ctk.CTkLabel(
    frame,
    text="Arraste a planilha aqui ou clique em Selecionar Base",
    width=500,
    height=80
)
label_arquivo.pack(pady=15)

# área que aceita arrastar arquivo
label_arquivo.drop_target_register(DND_FILES)
label_arquivo.dnd_bind("<<Drop>>", lambda e: arrastar_arquivo(e))

botao_selecionar = ctk.CTkButton(
    frame,
    text="Selecionar Base",
    command=selecionar_arquivo
)
botao_selecionar.pack(pady=10)

label_saida = ctk.CTkLabel(
    frame,
    text="Nenhum local de saída escolhido",
    width=500,
    height=60
)
label_saida.pack(pady=10)

botao_salvar = ctk.CTkButton(
    frame,
    text="Escolher Onde Salvar",
    command=salvar_arquivo
)
botao_salvar.pack(pady=10)

botao_executar = ctk.CTkButton(
    frame,
    text="Executar",
    command=processar
)
botao_executar.pack(pady=20)

app.mainloop()
