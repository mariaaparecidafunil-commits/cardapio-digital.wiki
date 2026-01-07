# Estrutura do Banco de Dados

O banco principal se chama, no exemplo, `lanche`.  
Abaixo um resumo das tabelas mais importantes e sua função.

---

## 🧾 Pedidos & Itens

### `pedidos`

- `id`
- `cliente_nome`
- `cliente_endereco`
- `telefone`
- `forma_pagamento`
- `total`
- `custo_total`
- `data`
- `status`

**Uso:** Registro de cada pedido feito pelo cliente (delivery).

### `itens_pedido`

- `id`
- `pedido_id` → FK para `pedidos.id`
- `produto_id` → FK para `produtos.id`
- `variacao_id` → FK para `produtos_variacoes.id` (opcional)
- `quantidade`
- `preco`
- `adicionais` (texto livre)
- `remocoes` (texto livre)
- `observacao` (texto livre)

**Uso:** Itens de cada pedido, com possíveis adicionais/remover ingredientes.

---

## 🍔 Catálogo: Produtos, Categorias, Opcionais

### `categorias`

- `id`
- `nome`
- `ordem`
- `imagem`
- `ativo`

### `produtos`

- `id`
- `nome`
- `preco_industrial`
- `preco_frango`
- `preco_artesanal`
- `ingredientes`
- `imagem`
- `categoria_id` → FK `categorias.id`
- `ativo`
- `ordem`
- `custo_atual`
- `margem_atual`

### `produtos_variacoes`

- `id`
- `produto_id` → FK `produtos.id`
- `nome`
- `nome_variacao`
- `preco_venda`
- `custo_total`
- `atualizado_em`

### `opcionais`

- `id`
- `produto_id` (opcional, pode ser 0/NULL quando uso geral)
- `nome`
- `preco`
- `custo`

### `produto_opcional`

- `id`
- `produto_id`
- `opcional_id` → FK `opcionais.id`

---

## 🧂 Insumos & Custos

### `insumos`

- `id`
- `nome`
- `unidade` (un, kg, fatia, porção…)
- `preco_unit`
- `estoque`
- `criado_em`

### `produto_insumo`

- `id`
- `produto_id` → FK `produtos.id`
- `insumo_id` → FK `insumos.id`
- `quantidade` (quanto daquele insumo entra no lanche)

### `variacao_insumo`

- `id`
- `variacao_id` → FK `produtos_variacoes.id`
- `insumo_id` → FK `insumos.id`
- `quantidade`

### `estoque_movimentacoes`

- `id`
- `insumo_id` → FK `insumos.id`
- `tipo` (entrada / saída / ajuste)
- `quantidade`
- `valor_unit`
- `descricao`
- `criado_em`

### `produto_custos`

- `id`
- `produto_id` → FK `produtos.id`
- `preco_venda`
- `custo_total`
- `lucro_bruto`
- `margem_bruta`
- `calculado_em`

**Uso:** Histórico de cálculos de custo/margem para um produto.

---

## 💰 Financeiro

### `categorias_movimento`

- `id`
- `nome`
- `preco` (opcional)
- `tipo` (`entrada` ou `saida`)

### `movimentos`

- `id`
- `categoria_id` → FK `categorias_movimento.id`
- `data`
- `tipo` (`entrada` / `saida`)
- `cliente`
- `forma_pagamento`
- `descricao`
- `observacao`
- `valor`
- `valor_total`
- `criado_em`

### `movimentos_itens`

- `id`
- `movimento_id` → FK `movimentos.id`
- `categoria_id` → FK `categorias_movimento.id`
- `nome`
- `quantidade`
- `preco_unit`
- `subtotal`

### `custos_fixos`

- `id`
- `descricao`
- `valor`
- `mes_referencia`
- `criado_em`

---

## 👥 Usuários e autenticação

### `usuarios`

- `id`
- `nome`
- `usuario`
- `login`
- `senha_hash` (bcrypt)
- `perfil` (`admin` / `auxiliar`)
- `ativo`

---

Essa é apenas uma visão geral.  
Para ver a estrutura completa, consulte o arquivo `.sql` na pasta `db/`.
