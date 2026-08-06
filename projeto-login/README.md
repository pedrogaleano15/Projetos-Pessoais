# Projeto Sistema de Login (Flask)

Sistema de login e registro de usuários construído com o framework web Flask em Python. Utiliza um banco de dados SQLite para armazenar os usuários, com as senhas protegidas por hash (bcrypt) antes de serem salvas.

## Funcionalidades

* Registro de novos usuários (nome de usuário e senha), com verificação de usuário já existente.
* Hash de senha com `Flask-Bcrypt` (a senha nunca é armazenada em texto puro).
* Login de usuários existentes, com mensagens de erro (`flash`) em caso de falha.
* Sessão de usuário gerenciada pelo `Flask-Login`.
* Página de dashboard protegida (`@login_required`), acessível apenas para quem está logado.
* Logout.

## Tecnologias utilizadas

* **Python 3**
* **Flask** — framework web.
* **Flask-SQLAlchemy** — ORM para o banco de dados SQLite.
* **Flask-Login** — gerenciamento de sessão/autenticação.
* **Flask-Bcrypt** — hash de senhas.
* **HTML + Jinja2 + Bootstrap 5 (via CDN)** — interface do usuário.

## Estrutura do projeto

* `app.py` — aplicação Flask (modelo `User`, rotas de login/registro/dashboard/logout).
* `templates/` — páginas HTML (`base.html`, `login.html`, `register.html`, `dashboard.html`).
* `requirements.txt` — dependências Python.
* `instance/users.db` — banco SQLite criado automaticamente na primeira execução (não versionado, ver `.gitignore`).

## Instalação e execução

```bash
cd projeto-login

# criar e ativar um ambiente virtual (opcional, recomendado)
python -m venv .venv
.\.venv\Scripts\activate   # Windows
source .venv/bin/activate  # Linux/Mac

# instalar dependências
pip install -r requirements.txt

# executar
python app.py
```

Acesse `http://127.0.0.1:5000` no navegador. O banco `users.db` é criado automaticamente na primeira execução.

## Observação

O `SECRET_KEY` do Flask em `app.py` está fixo no código como valor de exemplo (`'sua_chave_secreta_aqui'`). Isso é aceitável para rodar localmente, mas em um cenário real de produção o ideal é carregar esse valor de uma variável de ambiente em vez de deixá-lo no código-fonte.
