# 🖥️ Formulário de Cadastro e Login — Interface (React)

Interface web para entrar ou criar uma conta e ver a lista de pessoas cadastradas.
Consome a API do projeto [formulario-cadastro-backend](https://github.com/Ledk07/formulario-cadastro-backend), feita em Spring Boot.

![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white)

## 📌 Funcionalidades

- **Tela única de login e cadastro** (`/`): um botão alterna entre os dois modos
- **Cadastro** com nome, e-mail, senha e data de nascimento
- **Mensagens de erro da API** exibidas na tela (ex.: e-mail já cadastrado, senha incorreta)
- **Lista de cadastros** (`/cadastros`): tabela com nome, e-mail e data de nascimento
- Navegação entre páginas com React Router

## 🧱 Estrutura

```
src/
├── App.jsx            # Rotas da aplicação
├── Auth.jsx           # Formulário de login / cadastro
├── ListaCadastro.jsx  # Tabela de pessoas cadastradas
└── main.jsx           # Ponto de entrada
```

## 🚀 Como executar

**Pré-requisitos:** Node.js 20+ e a [API](https://github.com/Ledk07/formulario-cadastro-backend) rodando em `http://localhost:8080`.

```bash
git clone https://github.com/Ledk07/formulario-cadastro-frontend.git
cd formulario-cadastro-frontend
npm install
npm run dev
```

Abra o endereço mostrado no terminal (normalmente `http://localhost:5173`).

## 🧭 Próximos passos

- [ ] Guardar o endereço da API em variável de ambiente (`VITE_API_URL`)
- [ ] Proteger a rota `/cadastros` para quem está logado
- [ ] Separar os estilos em CSS e deixar o layout responsivo
- [ ] Editar e excluir cadastros pela interface

## 👤 Autor

**Esdras Sales Nobre** — [LinkedIn](https://www.linkedin.com/in/esdras-nobre-ledk07/) · [Portfólio](https://ledk07.github.io)
