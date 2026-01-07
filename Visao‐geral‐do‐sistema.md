# Visão geral do sistema

## 🧱 Stack e tecnologias

- **Linguagem:** PHP (estilo simples, procedural, sem framework)
- **Banco de dados:** MySQL / MariaDB
- **Front-end:** HTML + CSS + Bootstrap
- **Sessões PHP:** controle de login de admin/usuários
- **Sem dependências externas complexas** (fácil de rodar em hospedagem compartilhada)

---

## 🗂 Estrutura básica de pastas

Resumo das pastas principais:

- `/` (raiz)
  - `index.php` – Página pública inicial do cardápio.
  - `produtos.php`, `categorias.php`, `meu-pedido.php`, etc. – Fluxo do cliente.
  - `status.php`, `pedido_status.php` – Status de pedido.

- `/admin`
  - `index.php` – Dashboard do painel.
  - `pedidos.php`, `pedidos_lista.php` – Gestão de pedidos.
  - `produtos.php`, `categorias.php`, `opcionais.php` – Gestão de catálogo.
  - `insumos.php`, `composicao.php` – Controle de insumos / ficha técnica.
  - `relatorios.php`, `financeiro.php` – Visão de vendas e movimentos financeiros.
  - `login.php`, `login_check.php`, `logout.php` – Autenticação.
  - `sons/alerta.mp3` – Som de novo pedido no admin.

- `/backend`
  - `config.example.php` – Modelo de configuração (host, usuário, senha, banco).
  - `conexao.php` – Cria a conexão com o banco (usa as constantes do `config.php`).
  - `salvar_pedido.php` – Recebe e grava pedidos feitos na parte pública.

- `/db`
  - Dump `.sql` com estrutura e alguns dados de exemplo do banco (tabelas, inserts, constraints).

---

## 🎯 Objetivo do sistema

O foco do sistema é ser:

- Simples de instalar
- Simples de operar
- Rodar em hospedagem compartilhada comum (tipo Locaweb)
- Servir como:
  - Sistema real de delivery
  - Exemplo de projeto PHP + MySQL para estudo
  - Base para melhorias futuras (mais automatização, integrações, etc.)
