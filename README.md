```markdown
# ProjIntegrado SIGE

Sistema Integrado de Gestão Escolar (SIGE). Este projeto é uma aplicação web completa composta por um frontend moderno em React e um backend (API) em Python.

## 🛠️ Tecnologias Utilizadas

**Frontend:**
- **Vite** (Build tool rápida)
- **React** com **TypeScript**
- **Tailwind CSS** (Estilização)
- **shadcn-ui** (Componentes de UI)

**Backend:**
- **Python**
- **FastAPI** (Framework de API)
- **SQLAlchemy** (ORM para base de dados)

---

## Como Executar o Projeto

Para o sistema funcionar corretamente, é necessário rodar o servidor (Backend) e a interface (Frontend) simultaneamente.

### Pré-requisitos
Certifica-te de que tens instalados:
- [Node.js](https://nodejs.org/) (para o frontend)
- [Python](https://www.python.org/) (para o backend)

### 1. Inicializar o Backend (Servidor)

O backend encontra-se na pasta `backend`. É recomendável usar um ambiente virtual para instalar as dependências.

1. Abra o terminal e entre na pasta do backend:
   ```bash
   cd backend

```

2. Crie e ative o ambiente virtual (recomendado):
* **Windows:**
```bash
python -m venv venv
.\venv\Scripts\activate

```


* **Linux/Mac:**
```bash
python3 -m venv venv
source venv/bin/activate

```




3. Instale as dependências do Python:
```bash
pip install -r requirements.txt

```


4. (Opcional) Popular a base de dados:
Se for a primeira vez, pode ser necessário correr o script de população:
```bash
python populate.py

```


5. Inicie o servidor:
```bash
uvicorn app.main:app --reload

```


*O servidor ficará ativo (geralmente em `http://localhost:8000`). Deixe este terminal aberto.*

### 2. Inicializar o Frontend (Interface)

Abra um **novo terminal** na raiz do projeto (não feche o do backend).

1. Instale as dependências do projeto:
```bash
npm install

```


2. Execute o projeto em modo de desenvolvimento:
```bash
npm run dev

```


3. Abra o link apresentado no terminal (ex: `http://localhost:5173`) no seu browser.



