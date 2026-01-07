# Roadmap / Melhorias Futuras

Algumas ideias de evolução para o projeto Cardápio Digital:

## 🔐 Segurança & boas práticas

- [ ] Melhorar validação de dados no `backend/salvar_pedido.php`.
- [ ] Padronizar `prepared statements` em todos os pontos com SQL.
- [ ] Melhorar tratamento de erros e logs.

## 💳 Pagamentos

- [ ] Integrar com Mercado Pago usando o `MP_ACCESS_TOKEN` do `backend/config.php`.
- [ ] Registrar transações na tabela `pagamentos`.
- [ ] Tela no admin para conciliar pagamentos.

## 📦 Estoque avançado

- [ ] Lançar saída de insumos automaticamente quando um pedido é concluído.
- [ ] Relatório de consumo de insumos por período.
- [ ] Alertas de estoque mínimo.

## 📊 Relatórios

- [ ] Relatório de vendas por produto.
- [ ] Relatório de margem por lanche.
- [ ] Relatório de faturamento diário/mensal.

## 🌐 Experiência do cliente

- [ ] Melhorar layout responsivo do cardápio para mobile.
- [ ] Página “meu pedido” com atualização automática de status (AJAX).
- [ ] Modo “QR Code” por mesa (para uso em salão).

---

Este roadmap é apenas uma lista de ideias.  
Quem quiser contribuir pode:
- Criar **issues** descrevendo melhorias.
- Abrir **pull requests** com código e explicação.
