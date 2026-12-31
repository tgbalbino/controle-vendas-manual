# 8. Contas a pagar

[Voltar ao índice](README.md)

Menu **Financeiro > Contas a Pagar**.

![Contas a pagar](img/40-pagar-lista.png)

A aba **Em Aberto** mostra o que falta pagar. Use os filtros (fornecedor, documento, categoria, datas e valores) e a **lupa**.

## Lançar uma conta

Clique em **Novo** (+).

![Novo título](img/41-pagar-novo.png)

| Campo | O que informar |
|---|---|
| Fornecedor | Para quem você deve |
| Categoria | Tipo de despesa (obrigatória): aluguel, energia, mercadorias... Veja [cadastros financeiros](11-cadastros-financeiros.md) |
| Centro de custo | Setor, se a loja separar |
| Conta financeira | De onde sairá o dinheiro (por exemplo, Conta Caixa) |
| Documento | Número da nota ou do boleto |
| Valor total | O valor **somando todas as parcelas** |
| Parcelas | Quantidade |
| Vencimento 1ª parcela | As demais vencem nos meses seguintes |

Clique em **Salvar** e confirme. Escolha sempre a categoria certa: é o que faz os relatórios financeiros terem sentido.

## Pagar (baixar)

1. Selecione o título.
2. Clique na **bandeira**.

![Baixa do título](img/42-pagar-baixa.png)

3. Confira a **data**, o **valor pago**, os **juros** e a **forma de pagamento**.
4. Clique em **Confirmar**.

> ℹ️ **Pagamento em dinheiro sem moeda para os centavos:** o sistema avisa quanto pagar, arredondado **para cima** (por exemplo, R$ 10,52 vira R$ 10,55). O título é quitado pelo valor dele e a saída do caixa registra o que foi pago. Vale também para o pagamento de vários títulos (um arredondamento sobre o total em dinheiro). A menor moeda é a da configuração do sistema.

## Pagar vários títulos de uma vez

1. Clique no botão **Baixar vários títulos** (lista com marcas, ao lado do botão de sair). Abre a aba **Baixar títulos a pagar**.
2. Se quiser, filtre por **fornecedor**, **documento**, **vencimento até** ou **Só vencidas** e clique em **Pesquisar**.
3. Marque os títulos, um a um ou pelos botões **Marcar os títulos vencidos** e **Marcar todos**.
4. Informe a **data do pagamento** e, se precisar, o percentual de **juros**.
5. Em **Formas de pagamento**, clique em **+ Forma**: ela já vem com o valor que falta. Para dividir, altere o valor e inclua outra forma.
6. Confira no quadro **Rateio** o que cada título recebe. Os juros são pagos primeiro, do vencimento mais antigo para o mais novo; se o dinheiro não bastar, o último fica com saldo.
7. Clique em **Baixar os títulos marcados** (`F1`), confira o resumo e confirme.

Se algum dos títulos tiver sido alterado ou pago por outra pessoa enquanto a lista estava aberta, **nenhum** é baixado: clique em **Pesquisar** e tente de novo. Para desfazer um pagamento, estorne um lançamento por vez no **Histórico de Baixas** (um título pago com duas formas tem dois lançamentos).

## Ver e estornar pagamentos

Na aba **Histórico de Baixas**, selecione o pagamento errado e clique em **Estornar Baixa**. O título volta a ficar em aberto.

![Histórico de baixas](img/43-pagar-historico.png)

## Alterar ou excluir um título

- Título **sem pagamento** pode ser alterado (lápis) ou excluído (lixeira).
- Título **com pagamento**: estorne a baixa antes de excluir.
- A exclusão pede um **motivo**. O título não é apagado: fica como **cancelado**.

## Comissão de vendedor

Antes de calcular, informe os percentuais:

- **Vendedor:** no cadastro da pessoa, aba **Vendedor**. Veja [configurar a comissão do vendedor](03-pessoas.md#configurar-a-comissão-do-vendedor).
- **Mecânico da ordem de serviço:** no cadastro do serviço, como explicado em [comissão do mecânico](#comissão-do-mecânico).

A comissão é calculada em **Relatórios > Comissões** (abas **Resumo por vendedor** e **Detalhado por produto**, depois de **Gerar**) e processada no botão **Processar comissão**:

![Relatório de comissão](img/46-comissao-relatorio.png)

1. Escolha o período, o vendedor (um, vários em **Vários...** ou todos) e o **vencimento**.
2. Com **Gerar título** marcado, o sistema cria **um título a pagar por vendedor**, com o vendedor como credor e o documento `COM-<número do fechamento>`.
3. Só entram vendas com mais de 5 dias de finalizadas, porque depois disso a venda não pode mais ser cancelada. As mais recentes ficam para o próximo processamento.

**O que entra no cálculo**

- O percentual incide sobre o **total de cada item** da venda, já com os descontos.
- O período é o da **data da venda**, e não o do recebimento do cliente.
- Só **vendas finalizadas** geram comissão de vendedor. Devolução, bonificação, transferência, ajuste, despesa, baixa de estoque, ordem de serviço e garantia não geram (a devolução é abatida, como explicado mais abaixo).
- Item com percentual zero não entra no fechamento.

Processar, reprocessar e desfazer exigem usuário **administrador** ou com acesso ao **financeiro**. O vencimento já vem preenchido com o **dia 5** do mês seguinte à data final do período, e pode ser alterado.

O sistema pergunta antes de processar e mostra o período, o vencimento e a regra dos 5 dias:

![Confirmar o processamento](img/46a-comissao-processar.png)

O resultado fica na aba **Fechamentos**, com o título gerado, o vencimento e, depois da baixa, a situação do título, o valor pago e a data do pagamento (na figura, o título já está pago). Dê dois cliques em um fechamento para ver as vendas e os produtos que entraram nele:

![Fechamentos de comissão](img/46b-comissao-fechamentos.png)

![Itens do fechamento](img/46c-comissao-itens.png)

A linha **Devolução** (valores negativos) é uma devolução de venda abatida neste fechamento, como explicado mais abaixo.

O valor e o percentual de cada venda ficam gravados no dia do processamento; mudar o percentual do vendedor depois não altera o que já foi processado.

**Pagar:** o título aparece neste Contas a Pagar como qualquer outro (documento `COM-<número>`, categoria **Comissões de vendedores**) e é pago pela baixa normal.

![Título da comissão em Contas a Pagar](img/46d-comissao-titulo-pagar.png)

Quando o título é quitado, o fechamento da comissão recebe a **data do pagamento** e o **valor pago**. Valor, vendedor e documento do título de comissão não podem ser alterados aqui.

**Devolução de venda:** quando a venda já foi processada e depois há uma devolução (passado o prazo de estorno da devolução), o próximo **Processar comissão** abate a devolução como um item negativo, com o mesmo percentual que foi pago na venda; ela aparece nos itens do fechamento com o tipo **Devolução**. Se as devoluções forem maiores que as vendas do período, não se gera fechamento nem título: o abatimento fica para o próximo processamento do vendedor.

**Desfazer:** em **Relatórios > Comissões > Fechamentos**, **Desfazer fechamento** cancela o título e libera as vendas para novo processamento; o histórico fica gravado. Se o título já tem pagamento, estorne primeiro a baixa (**Histórico de Baixas**). **Reprocessar** desfaz e refaz o período com os percentuais de hoje, para todos ou só para os vendedores escolhidos; quem já foi pago é pulado e listado no aviso.

### Comissão do mecânico

Quem executa o serviço da [ordem de serviço](23-ordem-de-servico.md) também pode receber comissão. Em **Cadastros > Serviços**, abra o serviço e informe o percentual padrão no campo **Comissão (%)**:

![Serviço com percentual de comissão](img/49-servico-comissao.png)

Se um mecânico recebe um percentual diferente nesse serviço, clique em **Comissão por mecânico...**, escolha o mecânico, informe o percentual e clique em **Gravar**. Essa exceção vale no lugar do padrão; **Remover exceção** volta ao padrão. Só aparecem as pessoas com o papel **É Mecânico/Técnico**.

![Comissão por mecânico](img/49a-comissao-mecanico.png)

A comissão sai do **valor do serviço** na OS **concluída**, para o mecânico informado naquele serviço, e entra no mesmo **Processar comissão**, com o mesmo prazo de 5 dias. Peças e OS de garantia não geram comissão de mecânico.

## Contas que se repetem

Para aluguel, internet, contador e outras contas mensais: **Financeiro > Contas Recorrentes**.

![Conta recorrente](img/44-recorrente.png)

1. Clique em **Novo** e informe descrição, categoria, valor, **dia do vencimento** e o intervalo em meses. Escolha a categoria pelo botão `...`.
2. Salve.
3. Para criar os títulos no contas a pagar, clique na **bandeira** (gerar) e confirme.

![Confirmação da geração](img/45-recorrente-gerar.png)

O sistema informa quantos títulos foram gerados. Confira-os em **Contas a Pagar**.

Faça a geração no começo de cada mês. Conta que acabou: desmarque **Ativo**.
