# 7. Recebimentos

[Voltar ao índice](README.md)

Aqui se recebe o que foi vendido **a prazo**. Venda paga na hora (dinheiro ou Pix) não aparece como parcela a receber.

![Menu Receber](img/03-menu-receber.png)

## Receber parcelas

Menu **Financeiro > Receber > Recebimento de Nota/Duplicata** (atalho `F8`).

### 1. Localizar

Informe o **cliente** (ou o documento, o vencimento, ou marque **Só vencidas**) e clique na **lupa**.

![Parcelas do cliente](img/30-receber-pesquisa.png)

O documento é o número da venda seguido da parcela: `0115345-02` é a 2ª parcela da venda 115345.

### 2. Marcar, informar o pagamento e confirmar

![Recebimento preenchido](img/31-receber-formas.png)

1. **Marque** as parcelas que o cliente vai pagar.
2. Clique em **+ Forma**, escolha como ele pagou e o valor. **Preencher com o saldo** completa o que falta.
3. Clique no **✓ verde** (ou `F1`).

Antes de confirmar, confira:

- **Data do pagamento**;
- **Juros** das parcelas atrasadas;
- **Rateio**: mostra o que será quitado e o que ficará parcial;
- **Troco**: só existe para dinheiro.
- **Falta de moeda**: se o dinheiro cobre tudo menos a fração que não existe em moeda (menor moeda do caixa, 0,05 por padrão), a parcela é quitada e a diferença fica como **arredondamento**. A tela mostra *A receber (arredondado em ...)* e o recibo traz a linha. Ex.: deve 10,52, cobra 10,50. Pagamento parcial, Pix, cartão e cheque não arredondam.

Se o cliente pagar **menos** que o total marcado, o sistema quita o que der e deixa o resto em aberto (**parcial**).

![Confirmação](img/32-receber-confirma.png)

### 3. Recibo

Responda **Sim** para imprimir o recibo, que abre no navegador.

![Recibo](img/33-recibo.png)

### Segunda via do recibo

**Financeiro > Receber > Consulta de recebimentos.** Clique na **lupa**, selecione o recebimento e clique na **impressora**. Essa tela não estorna nada.

## Consultar o que há para receber

**Financeiro > Receber > Consulta de receber.** É somente leitura: filtre por cliente, vencimento, vendedor ou situação e clique na lupa. No rodapé aparecem quantidade, valor, recebido e saldo.

![Consulta de receber](img/34-consulta-receber.png)

## Consultar o que já foi recebido

**Financeiro > Receber > Consulta de recebimentos.** Cada linha é um recebimento (um recibo). Clique no **+** para ver as duplicatas e as formas de pagamento que entraram juntas. **Expandir tudo** abre todas de uma vez.

![Consulta de recebimentos](img/36-consulta-recebimentos.png)

- **Duplicata:** digite o número, ou número e parcela (por exemplo, 115345-2). Aparece o recibo inteiro que pagou aquela parcela, já aberto.
- **Filtrar por:** *Data do recebimento* é a data informada na hora de receber; *Data do lançamento* é o dia em que foi registrado no sistema. Marque as caixas **de** e **até** para usar o período.
- **Situação:** troque para *Todos* ou *Estornados* para ver os estornos, com quem estornou, quando e o motivo (nas últimas colunas).

Uma duplicata paga com duas formas aparece em duas linhas.

## Estornar um recebimento

Lançou errado? **Financeiro > Receber > Estorno de Recebimento.**

![Estorno de recebimento](img/35-estorno-recebimento.png)

1. Pesquise pelo número do recebimento (está no recibo), cliente, duplicata ou data.
2. Clique no **+** e confira o que entrou naquele recebimento.
3. Clique na **seta vermelha** (estornar) e informe o motivo.

O estorno desfaz **todas as parcelas daquele recebimento**, que voltam a ficar em aberto. Depois, receba novamente do jeito certo. **O que foi recebido junto é estornado junto.** Se várias parcelas, ou várias formas de pagamento, entraram no mesmo recebimento, não dá para estornar só uma delas:

- no **Cancelamento de Nota/Duplicata**, ao estornar uma dessas baixas o sistema mostra o recebimento completo e pergunta se deseja estornar tudo;
- para **cancelar uma duplicata** que foi recebida junto com outras, estorne primeiro o recebimento e depois cancele.

Uma baixa que foi recebida sozinha continua podendo ser estornada no **Cancelamento de Nota/Duplicata**.
