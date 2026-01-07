Welcome to the cardapio-digital wiki!
# 🍔 Cardápio Digital – Mimoso Lanches

Este repositório contém o código-fonte do **Cardápio Digital da Mimoso Lanches**, um sistema real de produção usado em uma lanchonete de delivery.

O sistema permite:

- Exibir o cardápio online (lanches, bebidas, opcionais)
- O cliente montar o pedido e enviar para a loja
- Acompanhar o status do pedido
- Controle interno de:
  - Produtos e categorias
  - Opcionais
  - Insumos e ficha técnica dos lanches
  - Custos, movimentos e financeiro básico

---

## 📂 Seções da Wiki

- [Visão geral do sistema](./Visao-geral-do-sistema)
- [Instalação & Configuração](./Instalacao-e-configuracao)
- [Guia do Admin (uso do sistema)](./Guia-do-Admin)
- [Estrutura do Banco de Dados](./Estrutura-do-Banco)
- [Roadmap / Melhorias Futuras](./Roadmap)

---

## ⚠ Aviso importante

- Este projeto foi adaptado para **uso público**, sem dados sensíveis:
  - O arquivo `backend/config.php` **não é versionado**.
  - Existe um arquivo `backend/config.example.php` com o modelo da configuração que o usuário deve copiar/preencher.
  - O banco de dados de exemplo está em `db/` apenas para fins de estudo.
