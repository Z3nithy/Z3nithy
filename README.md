![Header Animado](https://capsule-render.vercel.app/api?type=waving&color=timeGradient&height=200&section=header&text=Bem-vindo%20ao%20meu%20Perfil!&fontSize=40&animation=fadeIn)

# 🚀 Olá, eu sou Wellington!

"No Back-End eu garanto a velocidade, a segurança e o fluxo. Na Ciência de Dados eu encontro os padrões escondidos na confusão. Tudo isso impulsionado por muito Python e café." ☕🐍

Portfólio: https://zenithy.onrender.com/

### 💻 Desenvolvedor Back-End & 📊 Entusiasta de Data Science

Seja bem-vindo ao meu perfil! Sou apaixonado(a) por arquitetar sistemas robustos no **Back-End** e extrair insights valiosos de grandes volumes de dados através da **Ciência de Dados**.

---

## 🛠️ Tecnologias & Ferramentas

### ⚙️ Back-End & Engenharia
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)

### 📈 Ciência de Dados & Analytics
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit_learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Power Bi](https://img.shields.io/badge/power_bi-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)



---

## ⚡ O que acontece quando você junta Back-End + Data Science?

> "Dados sem contexto são apenas números. APIs sem dados são apenas rotas vazias."

Aqui está um trecho de código onde conecto uma API RESTful para processar pipelines de dados:

```python
from fastapi import FastAPI
import pandas as pd

app = FastAPI(title="Data Processing API")

@app.post("/analyze/")
async def analyze_data(payload: dict):
    # Converte os dados recebidos via JSON para um DataFrame
    df = pd.DataFrame(payload["data"])
    
    # Processamento e pipeline de análise
    summary = df.describe().to_dict()
    
    return {
        "status": "success",
        "insights": summary
    }
