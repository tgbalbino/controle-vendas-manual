# 6. Vendas (sem nota fiscal)

[Voltar ao índice](README.md)

Menu **Operações > Saídas > Vendas** (atalho `F3`).

## Situações da venda

| Situação | Significado |
|---|---|
| **Digitação** | Está sendo preenchida e ainda não foi salva |
| **Aberta** | Salva, mas **não finalizada**: ainda pode ser alterada |
| **Faturada** | Finalizada: baixou estoque e gerou o financeiro. **Não se altera** |
| **Cancelada** | Desfeita, mas continua registrada |

## Passo 1: cliente e vendedor

Na lista de vendas, clique em **Novo** (+).

![Nova venda](img/21-venda-nova.png)

Informe o **cliente** e o **vendedor**: digite parte do nome e tecle `Enter`, ou use o botão `...`. Confira o nome escolhido.

## Passo 2: produtos

Clique no **+** ao lado da lista de itens, escolha o produto, informe a **quantidade** e, se for o caso, o desconto. Clique em **Salvar**. Repita para cada produto.

![Item da venda](img/22-venda-item.png)

![Venda com itens](img/23-venda-itens.png)

## Passo 3: salvar

Clique no **✓**. A venda fica **Aberta** e ganha um número.

## Passo 4: informar o pagamento

Com a venda aberta, clique no **lápis** (Alterar) e depois no botão **$** (Acertos e pagamentos).

![Acertos](img/24-venda-acerto.png)

- Informe quanto foi pago em **Dinheiro**, **Cartão**, **Cheque** ou **Pix**. A seta ao lado do campo preenche com o que falta.
- Pode combinar formas: parte em dinheiro e parte a prazo.
- **Troco** é calculado quando o valor em dinheiro passa do total.
- O quadro **Restante** precisa chegar a zero.

### Venda a prazo (duplicata)

1. Preencha o campo **Duplicata** (a seta coloca o valor restante).
2. Clique no ícone de **lista** ao lado.
3. Escolha o **Parcelamento** e clique em **Processar**.
4. Confira vencimentos e valores e clique em **Confirmar**.

![Parcelas](img/25-venda-parcelas.png)

Clique em **Confirmar** nos acertos e no **✓** para salvar.

## Passo 5: finalizar

Clique na **bandeira**. O sistema finaliza a venda e oferece a impressão.

![Venda faturada e escolha da impressora](img/26-venda-faturada.png)

![Impressão da venda](img/27-venda-impressao.png)

Na venda a prazo, se a loja usar **promissórias**, escolha o tipo de impressora, imprima e peça a assinatura do cliente.

> Se aparecer "O total acertado é menor que o valor da venda", volte aos acertos e complete o pagamento.

## Consultar vendas

![Lista de vendas](img/20-venda-lista.png)

Na lista, use a **lupa** para filtrar (número, cliente, data) e clique em **Aplicar**. Se a lista vier vazia, informe um critério. A coluna **Imprimir** reimprime a venda.

## Cliente bloqueado

Ao escolher um cliente bloqueado, o sistema pede autorização:

![Cliente bloqueado](img/29-cliente-bloqueado.png)

Escolha o **motivo**, escreva a observação se pedida e use `F1` para informar a senha de liberação. A liberação fica registrada. `Esc` cancela.

## Cancelar uma venda

Na lista, clique na **lixeira** da linha, escolha o motivo e confirme.

![Cancelamento](img/28-venda-cancelar.png)

Regras:

- venda faturada há **mais de 5 dias** não pode ser cancelada (só por devolução: fale com o suporte);
- venda a prazo com parcela **já recebida** exige antes o [estorno do recebimento](07-recebimentos.md#estornar-um-recebimento);
- a venda cancelada **não desaparece**: fica registrada com o motivo.

Por isso, **confira cliente, itens e pagamento antes de clicar na bandeira**.
