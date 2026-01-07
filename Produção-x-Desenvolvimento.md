
---

## 4️⃣ Página: Guia do Admin (uso do sistema)

**Título:**  
`Guia-do-Admin`

**Conteúdo:**

```markdown
# Guia do Admin – Como usar o painel

Esta página resume as principais telas do painel `/admin` e o que cada uma faz.

---

## 🔑 Login

- Tela: `admin/login.php`
- Campos: usuário / senha.
- Perfis:
  - `admin` – acesso completo.
  - `auxiliar` – acesso mais limitado (dependendo da lógica implementada).

---

## 🏠 Dashboard

- Tela: `admin/index.php`
- Visão geral:
  - Atalhos para pedidos, produtos, relatórios, financeiro.
  - Pode exibir pedidos recentes ou algum resumo (dependendo da versão).

---

## 📝 Pedidos

- Telas principais:
  - `admin/pedidos.php`
  - `admin/pedidos_lista.php`
  - `admin/pedidos_novos.php`
- Funções:
  - Ver pedidos em aberto, em preparo, concluídos.
  - Alterar status dos pedidos.
  - Imprimir pedido em impressora comum ou térmica (arquivos `imprimir.php` / `imprimir_termica.php`).
  - Tocar som de alerta (`sons/alerta.mp3`) para novos pedidos.

---

## 🍔 Produtos & Categorias

- `admin/categorias.php`
  - Cadastrar/editar categorias (ex.: Lanches, Bebidas).
  - Definir ordem de exibição e se está ativa.

- `admin/produtos.php`, `admin/produto_novo.php`, `admin/produto_editar.php`
  - Cadastrar produtos (lanches, bebidas, sucos).
  - Preços:
    - Para categoria de Lanche: preço industrial/frango/artesanal.
    - Para bebidas/sucos: preço único.
  - Imagem do produto (upload para `/uploads/produtos`).
  - Ingredientes básicos para exibir no cardápio.

- `admin/opcionais.php`
  - Cadastrar opcionais (ex.: maionese extra, carne artesanal, refrigerantes).
  - Preço de venda e, opcionalmente, custo.

---

## 🧂 Insumos & Composição (Ficha técnica)

- `admin/insumos.php`
  - Cadastrar insumos (PÃO, CARNE INDUSTRIAL, CARNE ARTESANAL, QUEIJO, BACON, etc.).
  - Unidade (un, kg, porção, fatia…).
  - Preço unitário (custo).
  - Estoque.

- `admin/composicao.php`
  - Associa insumos a produtos e variações.
  - Define a quantidade de cada insumo usada no lanche.
  - Permite calcular:
    - **Custo total do lanche**.
    - **Lucro e margem** baseado no preço de venda.

- `produto_insumo` / `variacao_insumo`
  - Tabelas no banco que armazenam essas relações.

---

## 💰 Financeiro & Movimentos

- `admin/financeiro.php`
  - Exibe movimentos de caixa (entradas/saídas).
  - Integra pedidos (`movimentos` com descrição tipo “Venda pedido #123”).
  - Permite registrar:
    - Gastos com insumos (carne, pão, bacon…)
    - Custos fixos (energia, gás, aluguel, etc.).

- Tabelas principais:
  - `movimentos`
  - `movimentos_itens`
  - `categorias_movimento`
  - `custos_fixos`

---

## 👥 Usuários

- Tabela `usuarios`
  - Campos: nome, login, senha hash (bcrypt), perfil (admin/auxiliar), ativo.
- Telas relacionadas:
  - `admin/painel_usuarios.php` (dependendo da versão usada).
- Funções:
  - Gerenciar quem pode acessar o painel admin.
  - Diferenciar acesso entre dono e auxiliares.

---

Este guia é um resumo. Para detalhes técnicos (SQL, relacionamentos), veja:  
➡ [Estrutura do Banco de Dados](./Estrutura-do-Banco)
