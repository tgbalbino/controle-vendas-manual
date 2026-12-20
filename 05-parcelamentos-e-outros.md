# 5. Parcelamentos e outros cadastros

[Voltar ao índice](README.md)

## Parcelamento

Menu **Cadastros > Parcelamento**. É a **condição da venda a prazo**: quantas parcelas e em quantos dias vence cada uma.

A lista mostra, para cada condição: o **código**, a **descrição**, o **número de parcelas**, os **prazos em dias** (por exemplo `30/60/90`), se usa o **dia do cliente**, se o **prazo é cumulativo**, **quantas vendas usam** a condição e se está **ativa**. Use a coluna de vendas para decidir se pode excluir (só as que nunca foram usadas) ou se é melhor deixar **Inativo**.

![Lista de parcelamentos](img/19b-parcelamento-lista.png)

![Cadastro de parcelamento](img/19-parcelamento.png)

1. Clique em **Novo** e dê um nome claro, que diga os prazos: "30/60/90" ou "ENTRADA + 2". O cursor já aparece na descrição ao incluir ou alterar.
2. Informe o **número de parcelas** e como os prazos são contados.
3. Preencha os dias de cada parcela (o botão **Preencher prazos** ajuda).
4. Confira com **Simular parcelas** antes de salvar.
5. Salve.

**Vários de uma vez.** Se a empresa vende de 1x até 18x, use o botão **Gerar em lote**: informe de quantas até quantas parcelas, os dias da primeira parcela, o intervalo e o modelo do nome (`{n}x` vira 1x, 2x, 3x...). A tela mostra a prévia; os nomes que já existem são ignorados.

**Lista de parcelamentos.** Além do código, da descrição e do número de parcelas, a lista mostra os **prazos de cada parcela** (por exemplo, 0/30/60), se o prazo é **cumulativo**, se usa o **dia do cliente**, quantas **vendas usam** o parcelamento e se está ativo.

Precisa de outra condição? **Crie outra.** Não mude os prazos de uma que já foi usada: coloque a antiga como **Inativo**.

## Parcelamento no aplicativo do vendedor

Depois de **exportar** (integração com o aplicativo) e de o vendedor **sincronizar**, os parcelamentos ativos e os feriados chegam ao aparelho.

- No pedido, ao acertar em **Duplicata**, o vendedor escolhe o **Parcelamento**. A lista traz os da forma de pagamento do pedido e os que não têm forma vinculada.
- Os vencimentos saem pela mesma regra da venda: prazos, dia de pagamento do cliente, domingos e feriados.
- **Manual** (informar os vencimentos) continua disponível, como antes. Sem parcelamento cadastrado, a tela do aplicativo não muda.
- Ao **importar** o pedido, a venda guarda o parcelamento escolhido. Os vencimentos do aplicativo são mantidos.
- Se eles forem diferentes do que o sistema calcula (por exemplo, um feriado cadastrado depois da última sincronização), o resumo da importação mostra **"Importado, mas confira os vencimentos do parcelamento"**, com as duas listas. O pedido entra do mesmo jeito: confira e, se precisar, ajuste no contas a receber.

No **portal ComVenda**, em **Pedidos**, o detalhe do pedido mostra o **Pagamento**: forma de pagamento, parcelamento, valores do acerto e as duplicatas.

## Outros cadastros

| Cadastro | Menu | Observação |
|---|---|---|
| Categoria de pessoa | Cadastros > Pessoa > Categoria | Agrupa clientes (varejo, atacado...) |
| Região e Rota | Cadastros | Para quem entrega ou visita por área |
| Tabela de preço | Cadastros > Preços > Tabelas de preço | Preços diferentes por tipo de cliente. Na mesma pasta: preço por cidade, preço promocional e ajuste em lote. Veja [Preços](19-tabelas-de-preco.md) |
| Motivos de estorno e liberação | Cadastros | Motivos pedidos ao cancelar ou liberar (administrador) |
| Cadastros financeiros | Financeiro > Cadastros financeiros | [Categorias de receita e despesa, centros de custo e contas](11-cadastros-financeiros.md) |

Vale a mesma regra: corrigir pode; **trocar o significado não**; excluir só o que nunca foi usado.
