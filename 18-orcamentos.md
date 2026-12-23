# 18. Orçamentos

[Voltar ao índice](README.md)

Menu **Operações > Saídas > Orçamentos**.

**Neste capítulo:** [o que é](#o-que-é-o-orçamento) · [consultar](#consultar-orçamentos) · [fazer](#fazer-um-orçamento) · [pagamento combinado](#pagamento-combinado) · [imprimir](#imprimir) · [alterar, copiar e cancelar](#alterar-copiar-e-cancelar) · [gerar a venda](#gerar-a-venda) · [mensagens](#mensagens-comuns)

## O que é o orçamento

É a proposta de preço entregue ao cliente antes da venda. Ele **não baixa o estoque**, **não gera financeiro** (nenhuma parcela, cheque ou cartão a receber) e não emite nota. Só quando vira venda é que passa a valer como venda.

| Situação | Significado | O que dá para fazer |
|---|---|---|
| **Aberto** | Aguardando o cliente decidir | Alterar, gerar venda, copiar, cancelar, imprimir |
| **Aberto (vencido)** | A validade passou | O mesmo; ao gerar a venda, o sistema pergunta antes |
| **Convertido** | Já virou venda | Abrir a venda, copiar, imprimir |
| **Cancelado** | O cliente desistiu ou foi feito errado | Copiar, imprimir |

## Consultar orçamentos

![Lista de orçamentos](img/82-orcamento-lista.png)

A lista abre com os orçamentos do último mês. Para procurar, informe o **período**, a **situação** (Todos, Abertos, Abertos vencidos, Convertidos em venda ou Cancelados) e, se quiser, o **cliente**; depois clique em **Filtrar**. A coluna **Venda** mostra o número da venda gerada.

| Botão | Para quê |
|---|---|
| **+** | Novo orçamento |
| **Lápis** | Abrir o orçamento selecionado |
| **Duas folhas** | Copiar para um novo |
| **Bandeira** | Gerar venda |
| **Seta curva** | Cancelar o orçamento |
| **Folha** | Abrir a venda gerada |
| **Impressora** | Imprimir |

## Fazer um orçamento

Clique em **Novo** (+).

![Novo orçamento](img/83-orcamento-novo.png)

1. Informe o **cliente** (`F1`) e o **vendedor** (`F2`), como na venda.
2. Confira a **data** e a **validade**. A validade já vem sugerida; pode ser alterada, mas não pode ser anterior à data.
3. Inclua os **produtos** no **+** ao lado da lista, como na [venda](06-vendas.md#passo-2-produtos-e-descontos). O desconto pode ser por produto ou no total (**Desc. no total**). Produto **inativo** não entra: o sistema avisa e limpa o campo.
4. Informe o **pagamento** (`F8` ou o botão verde ao lado do campo). Veja a seguir.
5. Se precisar, escreva a **observação**, que sai na impressão.
6. Salve com o **✓** (`F7`).

Os campos com `*` vermelho são obrigatórios, além de ao menos um produto. Se o cliente estiver bloqueado, o sistema pede o motivo e a senha de liberação, como na venda.

**Atalhos:** `F1` cliente, `F2` vendedor, `F3` novo, `F4` desistir da edição, `F5` gerar venda, `F6` lista, `F7` salvar, `F8` pagamento e `Ctrl+P` imprimir. `Esc` sempre pergunta antes de descartar ou fechar.

## Pagamento combinado

É a forma de pagamento que você combinou com o cliente. **É obrigatória** e pode ter **mais de uma forma**: dinheiro, cartão, cheque, Pix e duplicata (a prazo).

![Pagamento do orçamento](img/84-orcamento-pagamento.png)

1. Digite o valor em cada forma que o cliente vai usar. O botão **Restante** (`F1`) completa o que falta.
2. A soma precisa ser **igual ao total** do orçamento. O orçamento **não aceita troco**.
3. Clique em **Confirmar**.

**Para parcelar:** digite o valor em **Duplicata**, clique no botão da lista ao lado, escolha o **parcelamento**, clique em **Processar** e depois em **Confirmar**.

![Parcelas do orçamento](img/85-orcamento-parcelas.png)

Nada disso é cobrado ou lançado no financeiro: fica apenas anotado no orçamento. Os dados do cartão são pedidos somente na venda.

Se você mudar os produtos ou o desconto depois, o total deixa de bater com o pagamento. O campo passa a mostrar **CONFERIR (diferente do total)** e é preciso abrir o pagamento e ajustar antes de salvar.

## Imprimir

Use o botão da **impressora** (`Ctrl+P`). A impressão leva os dados da empresa, o número, a data, a validade, o cliente, o vendedor, os produtos, o total e o **pagamento combinado com os vencimentos**.

![Impressão do orçamento](img/86-orcamento-impressao.png)

## Alterar, copiar e cancelar

- **Alterar:** só o orçamento **aberto**. Abra-o, clique no **lápis**, mude o que precisar e salve.
- **Copiar:** serve para qualquer orçamento, inclusive convertido ou cancelado. Cria um novo, aberto, com a data de hoje e nova validade. Produtos desativados ou excluídos ficam de fora, com aviso.
- **Cancelar:** clique na **seta curva**, escolha o **motivo** e confirme. Um orçamento cancelado não volta; se o cliente mudar de ideia, copie.

![Cancelar orçamento](img/87-orcamento-cancelar.png)

## Gerar a venda

Quando o cliente aprovar, abra o orçamento (ou selecione na lista) e clique na **bandeira** (`F5`).

- Se o orçamento estiver **vencido**, o sistema pergunta se deve gerar a venda mesmo assim.
- Se o **preço** de algum produto mudou, o sistema pergunta. Deixe marcado para **manter os preços e descontos do orçamento**; desmarque para usar os preços atuais, sem os descontos.

![Preço mudou desde o orçamento](img/88-orcamento-gerar-venda.png)

A tela de venda abre preenchida com cliente, vendedor, produtos e pagamento. Os **vencimentos são recalculados** a partir da data da venda. Então:

1. Confira a venda e o pagamento (botão **$**). Se precisar, altere o pagamento.
2. **Salve** (`F7`). É neste momento que o orçamento passa a **Convertido**.
3. **Finalize** a venda, como em [Vendas](06-vendas.md#passo-5-finalizar): só a venda finalizada baixa o estoque e gera o financeiro.

Se desistir **antes de salvar** a venda, o orçamento continua aberto. Depois de salva, ele continua convertido, mesmo que a venda seja cancelada; para refazer, copie o orçamento.

Quando algo não vem do orçamento, ou precisa de atenção, o sistema avisa:

![Aviso ao gerar a venda](img/89-orcamento-aviso.png)

- **O total mudou** (por exemplo, usando os preços atuais): o pagamento não vai para a venda. O aviso mostra o que estava combinado, para você informar de novo.
- **Cartão:** abra o pagamento da venda (**$**) e clique em **Confirmar** para informar os dados do cartão.

## Mensagens comuns

| Mensagem | O que fazer |
|---|---|
| "No orçamento o total acertado precisa ser igual ao valor (sem troco)." | Ajuste os valores do pagamento para somar exatamente o total |
| "O acerto (...) está diferente do total do orçamento (...)" | Abra o pagamento (`F8`) e ajuste |
| "Já há um lançamento aberto: Orçamento nº ... Feche-o antes de abrir outro." | Feche a aba do orçamento que já está aberto |
| "O orçamento nº ... já foi convertido na venda nº ..." | A venda já existe. Para vender de novo, copie o orçamento |
| "O orçamento nº ... está cancelado." | Use **Copiar** para gerar um novo |

## Validade sugerida

O administrador define em **Administração > Configuração** (só administrador abre, e o sistema pede a senha dele), aba **Outras**, quadro **Orçamento**:

- **Validade padrão (dias):** quantos dias a validade recebe a partir da data.
- **Validade pode cair no sábado:** desmarcado, passa para a segunda-feira. Validade que cai no domingo sempre passa para a segunda.
