# 14. Fechamento do dia

[Voltar ao índice](README.md)

## Roteiro

1. [ ] **Vendas em aberto:** nada deve ficar sem finalizar por esquecimento.
2. [ ] **Vendas do dia** por forma de pagamento.
3. [ ] **Recebimentos do dia.**
4. [ ] **Despesas pagas** no dia, lançadas.
5. [ ] **Conferir o dinheiro** da gaveta.
6. [ ] [**Backup**](13-empresa-impressao-e-backup.md#backup-cópia-de-segurança).

## Relatórios de vendas

Menu **Relatórios e análises > Vendas**.

![Relatório de vendas](img/76-relatorio-vendas.png)

Escolha o relatório à esquerda, informe o período (para o fechamento, a data de hoje nos dois campos) e clique na **impressora**.

| Para saber | Use |
|---|---|
| O que ficou sem finalizar | **Vendas em Aberto** |
| Quanto vendeu | **Listagem das Vendas** |
| Quanto foi em dinheiro, cartão, Pix e a prazo | **Vendas - Pagamento** |
| O que mais saiu | **Vendas - Produto** |

Dá para filtrar por vendedor.

Em **Origem da Venda** escolha **Todas**, **Sistema (sem o PDV)**, **Aplicativo** ou **PDV**. A **Listagem das Vendas** mostra o nome do caixa na coluna **Caixa PDV** das vendas feitas no PDV.

## Relatórios de contas a receber

Menu **Relatórios e análises > Duplicatas (Recebidas / Receber)**.

![Relatório de contas a receber](img/75-relatorio-receber.png)

| Para saber | Use |
|---|---|
| O que vence ou está vencido | **Em aberto p/ data vencimento** |
| Quanto cada cliente deve | **Em aberto p/ Cliente** |
| O que foi recebido no período | **Recebimento p/ Data** |
| Movimento do caixa | **Caixa Resumo** ou **Caixa Detalhado** |

Para entregar a um cliente a situação dele: **Relatórios e análises > Cliente > Extrato Cliente**.

## Entradas e saídas avulsas

Dinheiro que entra ou sai **sem ser venda, recebimento ou conta a pagar** (uma despesa miúda paga na hora, por exemplo): **Financeiro > Lançamentos Financeiros**, botão **Incluir** (o ícone de "+" no topo).

![Lançamento avulso](img/77-lancamento-avulso.png)

Informe data, valor, **Receita** ou **Despesa**, categoria, conta financeira e um **histórico** que explique ("Troco comprado no mercado"). Clique em **Salvar** (ícone no topo da tela) para gravar e voltar à listagem, ou em **Cancelar** para desistir.

> Não lance aqui o que já está no sistema. Venda, recebimento de parcela e pagamento de conta já geram o seu registro: lançar de novo **conta o dinheiro duas vezes**.

## Conferir o que movimentou

**Financeiro > Lançamentos Financeiros.** A tela já abre com o mês corrente listado.

![Consulta de lançamentos](img/78-consulta-lancamentos.png)

Informe as datas e clique na **lupa**. O rodapé dos filtros mostra **Entradas, Saídas e Saldo** do período. Dá para filtrar por categoria, conta financeira e origem.

Transferência entre contas (a sangria do PDV para o cofre ou o banco, por exemplo) aparece na lista, mas não soma em Entradas, Saídas nem Saldo.

O saldo considera tudo o que está nos filtros, inclusive o que não é dinheiro vivo. Para conferir a gaveta, separe o que foi em dinheiro.

## Diferenças de caixa

Para ver de onde vêm os centavos e as sobras ou faltas, o administrador abre **Financeiro > Diferenças de caixa**. A tela abre no mês corrente e só consulta: nada é alterado.

![Diferenças de caixa](img/financeiro-diferencas-caixa.png)

Escolha o período e, se quiser, o **tipo** e o **operador**. Valor **negativo** é dinheiro a menos para a loja; positivo é a mais.

| Tipo | O que é |
|---|---|
| **Arredondamento** | Centavos que ficaram de fora por falta de moeda: na venda, no PDV, na ordem de serviço e no recebimento de parcela, o que a loja deixou de receber; na conta paga, na compra à vista e na devolução de venda, o que a loja pagou a mais. |
| **Troco deixado** | Troco que o cliente dispensou. |
| **Falta** ou **sobra de caixa** | Diferença no fechamento do turno do PDV, com a justificativa dada na conferência. |

- Os quadros do alto somam o que está na lista, e o **Saldo do período** junta os três.
- A aba **Por operador** mostra as mesmas somas de cada pessoa.
- **Exportar para Excel** salva a aba que está aberta.

Venda cancelada e recebimento, pagamento ou entrada estornados não aparecem.

## Se o dinheiro não bater

1. Procure venda ainda **aberta** ou finalizada com a forma de pagamento errada.
2. Procure recebimento não registrado.
3. Confira troco e despesas pagas sem lançamento.
4. **Não invente um lançamento para fechar a conta.** Anote a diferença e avise o responsável.
