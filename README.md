# Seleção FESF-SUS – 1 F.C

Este repositório foi desenvolvido para atender integralmente aos requisitos do **Item 01** da Formação Complementar do edital FESF-SUS para a função de **Desenvolvedor(a) de Sistema**.

O projeto consiste em um sistema funcional de triagem e gerenciamento de fila de pacientes para a Atenção Primária à Saúde.

---

## Tecnologias Utilizadas

* **Backend:** Python 3.12, FastAPI, Pydantic (Validação de dados) e Uvicorn.
* **Frontend:** React, Next.js 14+ (App Router) e Tailwind CSS (Estilização e Acessibilidade).

---

## Como Executar o Projeto Localmente

### 1. Pré-requisitos

Certifique-se de ter instalado em sua máquina:

* Python 3.10 ou superior
* Node.js 18 ou superior
* Gerenciador de pacotes npm

---

### 2. Configurando e Rodando o Backend (API FastAPI)

1. Abra o terminal e navegue até a pasta do backend:

   ```bash
   cd backend
   ```

2. Crie e ative um ambiente virtual (venv) para isolamento de pacotes:

    ```bash
   python3 -m venv ../venv
    source ../venv/bin/activate
   ```

3. Instale as dependências necessárias listadas no edital:

    ```bash
   pip install -r requirements.txt
   ```

4. Inicie o servidor de desenvolvimento da API:

    ```bash
   uvicorn main:app --reload
   ```

* A API estará disponível em: <http://127.0.0.1:8000>

* A documentação interativa e funcional (Swagger) pode ser acessada em: <http://127.0.0.1:8000/docs>

---

### 3. Configurando e Rodando o Frontend (React / Next.js)

1. Abra um novo terminal na raiz do projeto e entre na pasta do frontend:

   ```bash
   cd frontend
   ```

2. Instale os pacotes e dependências do ecossistema Node:

    ```bash
   npm install
   ```

3. Inicialize o servidor de desenvolvimento do Next.js:

    ```bash
   npm run dev
   ```

* O painel visual de triagem estará disponível no seu navegador em: <http://localhost:3000>
