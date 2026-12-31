# 24. Entrada de mercadoria (compra)

[Voltar ao índice](README.md)

Menu **Operações > Entradas > Compras**.

**Neste capítulo:** [para que serve](#para-que-serve) · [antes de começar](#antes-de-começar) · [lançar uma compra](#lançar-uma-compra) · [produtos](#incluir-os-produtos) · [frete e despesas](#frete-e-outras-despesas) · [pagamento (acertos)](#pagamento-acertos) · [finalizar](#finalizar-a-compra) · [consultar](#consultar-as-compras) · [estornar](#estornar-uma-compra) · [mensagens comuns](#mensagens-comuns)

## Para que serve

A entrada de compra registra a mercadoria que chegou do fornecedor. Ao **finalizar**, o sistema:

- **soma a quantidade ao estoque** de cada produto;
- **atualiza o custo** dos produtos com o valor da compra;
- gera o **contas a pagar** quando a compra é a prazo (ou registra o pagamento à vista).

Enquanto a compra está **Pendente**, nada disso acontece: você pode conferir e corrigir à vontade.

> ℹ️ Se você recebeu o **XML** da nota do fornecedor, não precisa digitar nada: veja [Importar o XML de uma compra](20-importar-xml-de-compra.md). A entrada nasce pronta, e você só revisa e finaliza.

O menu **Entradas** tem ainda **Devoluções de vendas** e **Outras Entradas**; esses dois não fazem parte deste capítulo.

![Menu Operações, Entradas](img/107-entrada-menu.png)

## Antes de começar

| O que | Onde | Observação |
|---|---|---|
| **Fornecedor** | [Pessoas](03-pessoas.md#cadastrar), papel **Fornecedor** | Só quem tem esse papel aparece na escolha |
| **Produtos** | [Produtos](04-produtos.md) | A compra só aceita produto já cadastrado |
| **Formas de pagamento** | [Parcelamentos e outros](05-parcelamentos-e-outros.md) | Usadas na aba **Acertos** |

## Consultar as compras

Ao abrir **Compras**, aparece a janela de filtros: informe o que procura (por exemplo, **Código da entrada igual a** um número) ou use **Últimos 30 dias**, e clique em **Aplicar**. Sem aplicar um filtro, a lista fica vazia.

![Lista de compras](img/108-entrada-lista.png)

| Botão | Para quê |
|---|---|
| **+** | Lançar uma compra nova |
| Lápis | Abrir a compra selecionada |
| Seta curva vermelha para a esquerda | [Estornar a compra](#estornar-uma-compra) |
| Seta circular vermelha | [Estornar o pagamento à vista](#se-a-compra-foi-paga-à-vista) |
| Impressora | Imprimir |
| Lupa | Voltar aos filtros |
| NF-e / Manifestação | Notas e manifestação do destinatário |

A coluna **Situação** mostra **Pendente**, **Finalizada** ou **Estornada**.

## Lançar uma compra

Clique no **+** da lista de compras. A tela **Entrada - Compra** abre já pronta para digitar, com a situação **Digitação**.

![Tela Entrada - Compra](img/109-entrada-nova.png)

1. Digite o **Número NF** e a **Série NF** da nota do fornecedor.
2. Escolha o **Fornecedor** no botão **...** ao lado do campo. Na janela de pessoas, selecione o fornecedor e clique na **seta para a esquerda** (selecionar).
3. Confira a **Dt. Emissão** (data da nota) e a **Dt. Entrada** (dia em que a mercadoria chegou). As duas já vêm com a data de hoje.
4. [Inclua os produtos](#incluir-os-produtos).
5. Se houver, informe [frete e despesas](#frete-e-outras-despesas).
6. Registre o [pagamento](#pagamento-acertos).
7. Salve com o **✓**. A compra fica **Pendente**.
8. Quando tudo estiver conferido, [finalize](#finalizar-a-compra).

![Escolher o fornecedor](img/110-entrada-fornecedor.png)

São obrigatórios (marcados com asterisco vermelho): **Número NF**, **Série NF**, **Fornecedor**, **Dt. Emissão** e **Dt. Entrada**.

> ⚠️ O **fornecedor não pode ser trocado depois que a compra tem produtos**. Se errou, exclua os produtos, troque o fornecedor e inclua de novo.

## Incluir os produtos

Na aba **Produto(s)**, clique no **+** à esquerda da grade.

![Incluir produto na compra](img/111-entrada-item.png)

1. Escolha o produto no botão **...**. A unidade e o último valor entram sozinhos.
2. Informe a **Quantidade** e o **Valor UN** (preço de compra, o que está na nota). Se a compra vem em outra unidade (uma caixa), informe a quantidade e o valor **da caixa** e preencha a unidade e o fator (veja abaixo).
3. Se houver desconto, use **%Desconto** ou **Valor Desc.**
4. Se quiser registrar o código que o fornecedor usa para o produto, preencha **Cód. Fornecedor**. Para produto com prazo de validade, marque **Validade** e informe a data.
5. Clique em **Salvar** para confirmar o item. A janela continua aberta para o próximo produto; ao terminar, clique em **Cancelar** para fechar.

### Comprar em caixa e vender por unidade

Na compra, o item tem a **UN estoque** (a da venda, não muda) e a **UN de compra** com o **Fator**: quantas unidades do estoque vêm em cada unidade comprada.

Exemplo: 2 caixas com 10 unidades, a R$ 50,00 a caixa. Informe **Quantidade** 2, **Valor UN** 50,00, **UN de compra** CX e **Fator** 10. A tela mostra: entram **20 UN** no estoque, a **R$ 5,00** cada, e o total é R$ 100,00.

- A próxima compra do mesmo produto e fornecedor já vem com a unidade e o fator usados.
- Se a unidade de compra for diferente da de estoque e o fator ficar 1, o sistema pergunta se é isso mesmo.
- Se a unidade do estoque não aceita fração (ex.: UN), a quantidade convertida precisa ser inteira.
- Lotes, saldo e devolução usam sempre a quantidade na unidade de estoque.

O **Vr. Total** é calculado (quantidade vezes valor, menos o desconto). A **quantidade precisa ser maior que zero**, e preço, desconto, frete e despesas não podem ser negativos.

![Produtos da compra](img/112-entrada-itens.png)

Use o lápis para alterar o produto selecionado, a lixeira para excluí-lo e o olho para só ver os dados. Na alteração mudam a quantidade, o valor, o desconto e os demais dados, mas **não o produto**: se o item foi lançado no produto errado, exclua e inclua o certo.

## Frete e outras despesas

Na aba **Totais da Entrada**, informe **Outras Despesas** e **Valor de Frete** e clique em **Aplicar**. O valor é **rateado** entre os produtos, e entra no custo de cada um. O **Valor Documento** mostra o total da nota.

![Totais da entrada](img/113-entrada-totais.png)

## Pagamento (acertos)

Na aba **Acertos**, clique no **+** e preencha a linha: **Forma de pagamento**, **Valor** e **Data**. Para pagar de uma só vez, o valor é o total da compra. O **Valor Restante** no rodapé mostra quanto ainda falta; ele precisa chegar a **R$ 0,00**.

![Acertos da compra](img/114-entrada-acertos.png)

| Forma | O que acontece ao finalizar |
|---|---|
| **Dinheiro** | Sai do caixa como pagamento à vista |
| **A prazo** | Gera as contas a pagar, uma por parcela (coluna **Parcelas**). Veja [Contas a pagar](08-contas-a-pagar.md) |
| **Pix, cartão ou cheque** | Peça o **detalhe** (botão **...** na coluna **Detalhe**) antes de finalizar; o total do detalhe precisa bater com o valor do acerto |

## Finalizar a compra

Com a compra salva (**Pendente**), clique na **bandeira** (**Finalizar**, tecla `F5`) e confirme em **Sim**.

Se o acerto em **Dinheiro** tiver centavos que não existem em moeda, a confirmação mostra quanto pagar, arredondado **para cima** (R$ 25,02 vira R$ 25,05). O acerto continua com o valor da compra e a saída do caixa registra o que foi pago. O mesmo vale para o dinheiro devolvido ao cliente na devolução de venda.

![Confirmar a finalização](img/115-entrada-finalizar.png)

Aparece **Entrada finalizada com sucesso** e a situação passa para **Finalizada**. Daí em diante a compra **não pode mais ser alterada**: para corrigir, é preciso [estornar](#estornar-uma-compra).

> ℹ️ A mesma nota (mesmo fornecedor, número e série, ou a mesma chave de NF-e) **não pode ser lançada duas vezes**. O sistema recusa a segunda.

## Estornar uma compra

Estornar desfaz a entrada: **devolve o estoque**, cancela as contas a pagar em aberto e deixa a compra **Estornada**. Use quando lançou a compra errada ou em duplicidade.

1. Na lista de compras, filtre e selecione a compra **Finalizada**.
2. Clique na **seta curva vermelha** (estornar).
3. Escolha o **motivo** na lista e clique em **Confirmar**.
4. Confirme em **Sim**.

![Motivo do estorno](img/116-entrada-estorno.png)

Aparece **Entrada estornada e estoque devolvido com sucesso**.

**Regras do estorno:**

- Só compra **finalizada** pode ser estornada, e **no prazo de 5 dias** contados da finalização. Depois disso, o caminho é a devolução ao fornecedor.
- Se um produto já foi vendido e o saldo ficaria **negativo**, o sistema lista os produtos e pede confirmação.
- O sistema **não deixa estornar** se houver título a pagar **já pago** ou **cheque emitido**.
- Compra que já tem **devolução ao fornecedor** não pode ser estornada: o que foi devolvido já saiu do estoque. O aviso mostra o número da devolução; se o estorno for mesmo necessário, cancele a devolução primeiro.
- O custo anterior do produto só volta se essa compra foi a **última** a alterá-lo.
- Uma entrada gerada pela **contagem de estoque** não é estornada por aqui.

### Se a compra foi paga à vista

Quando a compra tem pagamento em dinheiro, o sistema avisa e **não deixa estornar a entrada antes do pagamento**:

![Aviso de pagamento à vista](img/117-entrada-bloqueio-avista.png)

Primeiro estorne o pagamento: selecione a compra, clique na **seta circular vermelha**, escolha o motivo (por exemplo, **Forma de pagamento informada errada**) e confirme.

![Estornar o pagamento à vista](img/118-entrada-estornar-avista.png)

O sistema informa o total e avisa que a entrada continua finalizada. Confirme em **Sim** e, em seguida, estorne a compra como acima. Também dá para estornar o pagamento em **Financeiro > Consulta de Lançamentos Financeiros**. Quem faz isso precisa ser administrador ou ter acesso ao financeiro.

## Mensagens comuns

| Mensagem | O que fazer |
|---|---|
| Informe a "NF" / "Série da NF" / "Fornecedor" / "Data da Emissão" / "Data da Entrada" | Preencha o campo obrigatório |
| O fornecedor não pode ser alterado depois que a entrada possui itens | Exclua os produtos, troque o fornecedor e inclua de novo |
| A quantidade do produto deve ser maior que zero | Corrija a quantidade |
| Informe o detalhe do acerto "..." antes de finalizar | Clique no **...** da coluna **Detalhe** e informe Pix, cartão ou cheque |
| Somente uma entrada pendente pode ser finalizada | A compra já foi finalizada ou estornada |
| A entrada finalizada ou estornada não pode ser alterada | Estorne a compra e lance de novo, se necessário |
| Esta entrada gerou lançamento financeiro à vista. Estorne o pagamento antes de estornar a entrada | Siga [Se a compra foi paga à vista](#se-a-compra-foi-paga-à-vista) |

## Lotes e validade

Produtos com controle de lotes seguem as regras de [Lote e validade](25-lote-e-validade.md). Confira as quantidades e a validade antes de finalizar.
