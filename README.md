# 🛡️ PMESP Admin Suite

Plataforma gratuita e de código aberto desenvolvida em Python para facilitar atividades de **organização, produtividade e gestão administrativa**. O projeto reúne ferramentas para gerenciamento de documentos, processos, tarefas, patrimônio, relatórios e outras rotinas administrativas em uma interface moderna e intuitiva.

Desenvolvido para funcionar diretamente no Windows ou pelo navegador, com armazenamento local e sem obrigatoriedade de servidores externos, hospedagem ou assinaturas.

---

## ✨ Funcionalidades

- 🖥️ **Aplicativo Desktop:** Interface para Windows, com possibilidade de distribuição por executável `.exe`, dispensando a necessidade de abrir o terminal para utilizar o programa.
- 🌐 **Versão Web Local:** Acesso pelo navegador através de servidor executado no próprio computador, utilizando endereço `localhost`.
- 📊 **Dashboard Administrativo:** Painel inicial com indicadores, tarefas pendentes, processos em andamento, prazos próximos e atividades recentes.
- 📁 **Gestão de Processos:** Cadastro, acompanhamento, classificação, controle de prazos e histórico de movimentações.
- 📄 **Gerenciamento de Documentos:** Organização de arquivos, categorias, modelos editáveis e geração automatizada de documentos.
- 📅 **Agenda e Tarefas:** Controle de compromissos, prioridades, responsáveis, vencimentos e notificações.
- 📦 **Controle de Patrimônio:** Cadastro de materiais, inventário, movimentações, categorias e registros de manutenção.
- 👥 **Organização Administrativa:** Ferramentas demonstrativas para organização de equipes, setores e funções administrativas.
- 📈 **Relatórios Automatizados:** Geração de relatórios em PDF e Excel, com filtros e indicadores.
- 🔎 **Pesquisa Global:** Localização rápida de documentos, processos, tarefas e registros cadastrados.
- 🔐 **Usuários e Permissões:** Sistema de autenticação, controle de acesso e registro de alterações.
- 💾 **Backup e Restauração:** Ferramentas para proteger, exportar e recuperar os dados armazenados.
- 🔌 **Funcionamento Offline:** Prioridade para processamento local, sem necessidade de conexão permanente com a internet.

---

## 🛠️ Tecnologias

- **Python 3.12+:** Linguagem principal.
- **PySide6:** Interface gráfica do aplicativo Windows.
- **FastAPI:** Backend e API.
- **HTML5, CSS3 e JavaScript:** Interface Web.
- **SQLite:** Banco de dados local.
- **PostgreSQL:** Opção para ambientes multiusuário.
- **SQLAlchemy:** Gerenciamento de banco de dados.
- **Pandas:** Manipulação de dados e relatórios.
- **ReportLab:** Geração de documentos PDF.
- **OpenPyXL:** Exportação de planilhas Excel.
- **PyInstaller:** Empacotamento do aplicativo Windows.
- **Pytest:** Testes automatizados.

---

## 🚀 Instalação e Utilização

### 1. Pré-requisitos

- Windows 10 ou Windows 11.
- Python 3.12 ou superior.
- Git (opcional, para clonar o repositório).

### 2. Clonar o repositório

```bash
git clone https://github.com/st4rk1503/PMESP-Admin-Suite.git

cd PMESP-Admin-Suite
```

### 3. Criar ambiente virtual

```bash
python -m venv .venv
```

Ativar o ambiente:

```bash
.venv\Scripts\activate
```

### 4. Instalar dependências

```bash
python -m pip install --upgrade pip

pip install -r requirements.txt
```

### 5. Executar o sistema

```bash
python main.py
```

*Os comandos definitivos de inicialização serão atualizados conforme a implementação da versão funcional.*

---

## 🌐 Versão Web Local

Para executar a versão Web, inicie o servidor local:

```bash
uvicorn app.api.main:app --host 127.0.0.1 --port 8000
```

Acesse pelo navegador:

```text
http://localhost:8000
```

A execução local não exige domínio, hospedagem ou servidor externo.

---

## 🖥️ Gerar Executável Windows

O projeto utilizará PyInstaller para empacotar a aplicação em um executável.

Exemplo de comando:

```bash
pyinstaller --noconfirm --windowed --name "PMESP Admin Suite" main.py
```

O executável será disponibilizado na pasta `dist/`, após a configuração completa do empacotamento.

---

## 📁 Estrutura do Projeto

```text
PMESP-Admin-Suite/
│
├── app/
│   ├── core/              # Configurações e segurança
│   ├── database/          # Banco de dados e modelos
│   ├── api/               # Backend e endpoints
│   ├── desktop/           # Aplicação Windows
│   ├── web/               # Interface Web
│   ├── services/          # Regras de negócio
│   └── modules/
│       ├── dashboard/
│       ├── documents/
│       ├── processes/
│       ├── tasks/
│       ├── inventory/
│       ├── personnel_demo/
│       ├── reports/
│       ├── search/
│       ├── users/
│       └── backup/
│
├── tests/                 # Testes automatizados
├── scripts/               # Scripts auxiliares
├── docs/                  # Documentação
├── sample_data/           # Dados fictícios
├── requirements.txt
├── requirements-dev.txt
├── .env.example
├── .gitignore
├── README.md
└── main.py
```

---

## 🔒 Segurança e Privacidade

- Armazenamento local dos dados.
- Sem transmissão automática de informações para servidores externos.
- Senhas protegidas por hash.
- Controle de autenticação e permissões.
- Backup e restauração.
- Dados fictícios para demonstração.
- Não requer integração com sistemas institucionais.

**Importante:** O PMESP Admin Suite é um projeto independente, não oficial e sem vínculo, patrocínio ou homologação da Polícia Militar do Estado de São Paulo.

Não utilize o software para armazenar informações sigilosas, operacionais, documentos restritos ou dados pessoais institucionais sem as autorizações e validações necessárias.

---

## 📌 Licença

Este projeto é distribuído sob a licença **MIT**, permitindo utilização, modificação e redistribuição conforme os termos da licença.

---

## 👨‍💻 Autor

Desenvolvido por **[st4rk](https://github.com/st4rk1503)**.

Projeto de código aberto, gratuito e independente, criado com o objetivo de desenvolver ferramentas que facilitem a produtividade e a organização administrativa.

⭐ Se este projeto for útil para você, considere deixar uma estrela no GitHub e contribuir com sugestões e melhorias.

**Repositório:** https://github.com/st4rk1503/PMESP-Admin-Suite
