# 23. Ordem de serviço (OS)

[Voltar ao índice](README.md)

Menu **Operações > Ordem Serviço > Lançamento de OS**.

**Neste capítulo:** [para que serve](#para-que-serve-a-os) · [antes de começar](#antes-de-começar) · [abrir uma OS](#abrir-uma-os) · [o ativo do cliente](#o-ativo-do-cliente-impressora-teclado-veículo) · [serviços e peças](#serviços-e-peças) · [situações](#situações-da-os) · [imprimir](#imprimir) · [concluir e receber](#concluir-a-os-e-receber) · [entregar](#entregar) · [cancelar](#cancelar-a-os) · [garantia](#garantia) · [consultar](#consultar-uma-os) · [mensagens comuns](#mensagens-comuns)

## Para que serve a OS

A ordem de serviço registra o equipamento (ou veículo) que o cliente trouxe, o problema que ele relatou, os **serviços** feitos e as **peças** usadas. Ao ser **concluída**, ela gera a venda e o valor a receber do cliente.

> ℹ️ O menu **Ordem Serviço** só aparece se a loja usa OS. Quem liga é o administrador, em **Administração > Configuração**, aba **Outras**, quadro **Ordem de Serviço**, campo **Tipo de Ordem de Serviço** (veículo ou moto, ou equipamentos em geral). Com a opção "não usa OS", o menu fica escondido.

## Antes de começar

Cadastre antes, para poder escolher na OS:

| O que | Onde | Observação |
|---|---|---|
| **Cliente** | [Pessoas](03-pessoas.md#cadastrar) | O mesmo cadastro das vendas. Cliente bloqueado pede motivo e senha de liberação, como na [venda](06-vendas.md#cliente-bloqueado) |
| **Técnico / mecânico** | [Pessoas](03-pessoas.md#cadastrar), papel **É Mecânico/Técnico** | Só quem tem esse papel aparece como técnico responsável e como mecânico do serviço |
| **Serviços** | Cadastro de serviços | O que a loja cobra (por exemplo, manutenção preventiva) |
| **Condição de pagamento** | [Parcelamentos](05-parcelamentos-e-outros.md#parcelamento) | A OS usa a condição escolhida; se a OS não tiver uma, o sistema usa a de menor código |

## Abrir uma OS

![Tela da ordem de serviço](img/101-os-tela.png)

1. Clique em **Incluir** (**+**).
2. Informe o **cliente** (`F1` cadastra um cliente novo na hora). Os dados dele aparecem ao lado.
3. Escolha o **ativo** do cliente, o equipamento que está sendo recebido. Veja [o ativo do cliente](#o-ativo-do-cliente-impressora-teclado-veículo). O ativo é opcional: serviço sem equipamento identificado também pode ser lançado.
4. Confira a **data de entrada** e escolha o **técnico responsável**.
5. Em **Descrição do Serviço / Problema**, escreva o que o cliente relatou. Esse texto sai na impressão da entrada, para o cliente assinar.
6. Salve com o **✓**.

São obrigatórios o **cliente**, a **data** e a **descrição do serviço / problema**. A OS salva ganha o número e a situação **Aberta**.

| Botão | Para quê |
|---|---|
| **+** | Nova OS |
| **Lápis** | Alterar a OS aberta na tela |
| **✓** | Salvar |
| **X** | Desistir da edição |
| **Bandeira** (`Ctrl+F`) | Finalizar (concluir) a OS |
| **Lupa** (`F1`) | Pesquisar OS |
| **Impressora** (`Ctrl+P`) | Imprimir; a seta ao lado traz as outras impressões |
| **Iniciar**, **Aguardar peça**, **Entregar** | Mudam a [situação](#situações-da-os) |
| **Abrir garantia** | Abre uma [OS de garantia](#garantia) |
| **Cancelar OS** | [Cancela](#cancelar-a-os) a OS em andamento (aparece só quando a baixa de estoque pela OS está ligada) |

`Esc` sempre pergunta antes de descartar ou fechar.

## O ativo do cliente (impressora, teclado, veículo)

**Ativo** é o equipamento do cliente que entra para conserto: uma impressora, um teclado, um notebook, um veículo. O mesmo ativo pode ser usado em várias OS do cliente.

Ao lado de **Identificador do ativo**, clique em **...** (a OS precisa estar em edição). Abre a lista dos ativos do cliente, que mostra a descrição, o **tipo**, o **tipo de equipamento**, a marca, o modelo e o número de série.

![Escolher o ativo do cliente](img/104-os-ativo-selecao.png)

- `Enter` ou duplo clique: escolhe o ativo para a OS. Os dados dele (marca, modelo, tipo de equipamento e número de série) aparecem na tela da OS.
- Para localizar, digite em **Pesquisa**: o sistema procura pelo identificador, pelo número de série, pela placa e pela descrição.
- `F1`: cadastra um ativo novo para o cliente.
- `F2`: altera o ativo selecionado na lista. O **Tipo** não muda na alteração; se ele estiver errado, cadastre o ativo de novo com `F1`.

### Cadastrar um ativo

![Cadastro de ativo](img/105-os-ativo-cadastro.png)

| Campo | O que informar |
|---|---|
| **Tipo** | A classe do ativo: **Veículo**, **Equipamento**, **Elétrico/Eletrônico** ou **Outro**. Ela decide quais campos aparecem: **Veículo** pede a **placa**; **Elétrico/Eletrônico** mostra **voltagem**, **potência** e **garantia até** |
| **Tipo de equipamento** | O que o aparelho é: **Impressora**, **Teclado**, **Mouse**, **Monitor**, **Notebook**, **Computador**, **Celular / Tablet**, **Nobreak / Estabilizador**, **Roteador / Switch** ou **Outro**. É opcional, e fica desabilitado quando o tipo é Veículo |
| **Descrição** | Obrigatória. Por exemplo, "Impressora jato de tinta" |
| **Marca** e **Modelo** | Do fabricante |
| **Número de série** | Obrigatório para **Equipamento** e **Elétrico/Eletrônico** |
| **Identificador** | Um código seu (etiqueta, patrimônio), se houver |

Para uma impressora ou teclado, use **Tipo: Elétrico/Eletrônico** (ou Equipamento) e escolha **Impressora** ou **Teclado** em **Tipo de equipamento**.

Clique em **Salvar**. Sem o número de série, o sistema avisa e não grava:

![Aviso de número de série](img/106-os-ativo-sem-serie.png)

> ℹ️ A lista de tipos de equipamento vem pronta com os dez nomes acima. Ainda não há tela para incluir outros: peça ao suporte.

## Serviços e peças

Na parte de baixo da tela há as abas **Serviços** e **Peças**. Para lançar **peças** e **horas**, a OS precisa estar **salva**.

**Serviços:** os botões ao lado da lista são **Incluir**, **Alterar**, **Excluir** e **Lançar horas** do serviço selecionado. Cada serviço tem o seu **mecânico**, a quantidade, o valor e o desconto. As horas lançadas servem só para acompanhamento: não mudam o valor.

**Peças:** escolha o produto, a quantidade e o valor, como na [venda](06-vendas.md#passo-2-produtos-e-descontos). Se a loja deixou ligada a baixa de estoque pela OS, veja a marcação **Peça aplicada** em [Peças da ordem de serviço](12-estoque-e-precos.md#peças-da-ordem-de-serviço). Produto **inativo** não pode ser incluído.

Em **Totalizadores**, o **Valor a Pagar** é a soma dos serviços e das peças, já com os descontos. A OS pode ser concluída só com peças, sem serviço.

Depois que a OS é **concluída**, **entregue** ou **cancelada**, não dá mais para alterar peças nem serviços.

## Situações da OS

| Situação | Quando | O que dá para fazer |
|---|---|---|
| **Aberta** | OS nova | Alterar, lançar serviços e peças, **Iniciar**, concluir, cancelar |
| **Em execução** | Depois de **Iniciar** | Alterar, **Aguardar peça**, concluir, cancelar |
| **Aguardando peça** | Depois de **Aguardar peça** | Alterar, **Iniciar** de novo, concluir, cancelar |
| **Concluída** | Depois de **Finalizar OS** | **Entregar**, abrir garantia, imprimir |
| **Entregue** | Depois de **Entregar** | Abrir garantia, imprimir |
| **Cancelada** | Depois de **Cancelar OS** | Só consultar |

O nome da situação aparece no alto da tela, em **Status**. Cada mudança é guardada com o usuário e a data.

## Imprimir

Clique na seta ao lado da impressora:

![Menu de impressão da OS](img/102-os-menu-imprimir.png)

| Opção | O que sai |
|---|---|
| **Imprimir OS** (`Ctrl+P`) | A ordem de serviço: cliente, problema, ativo (tipo de equipamento, marca, modelo e número de série), serviços, valor das peças, desconto e total |
| **Imprimir entrada da OS (assinatura do cliente)** | O comprovante de entrada do equipamento, para o cliente assinar. Veja a seguir |
| **Relatório de serviços** | Os serviços lançados na OS aberta |

### Entrada da OS

Imprima no momento em que o cliente deixa o equipamento. A folha traz:

![Entrada da OS](img/103-os-entrada-impressao.png)

- o **número da OS** e a **data e hora de entrada**;
- o **cliente**, com telefone e endereço;
- o **equipamento recebido**: tipo, descrição, marca, modelo, número de série e identificador;
- o **problema relatado pelo cliente**, o texto da descrição da OS;
- a declaração de que os dados conferem e os campos para **assinatura do cliente**, **data** e **hora**.

Peça ao cliente que assine e preencha a data e a hora de próprio punho. Guarde a via assinada com a OS.

## Concluir a OS e receber

Antes de concluir, **simule o acerto**, a forma de pagamento combinada:

1. Com o **Valor a Pagar** correto, clique em **Simular acerto** e informe as formas de pagamento, como no [pagamento da venda](06-vendas.md#passo-4-acertos-pagamento). O total precisa ser **igual ao Valor a Pagar**. Uma simulação nova substitui a anterior.

   Em **dinheiro** sem moeda para os centavos, o sistema cobra o valor arredondado **para baixo** (por exemplo, R$ 80,24 vira R$ 80,20; o aviso aparece na própria janela e **F1** já preenche o valor certo). Ao concluir, a diferença entra como desconto na venda da OS.
2. Se você mudar serviços ou peças **depois** de simular, o sistema pede para simular de novo.
3. Clique em **Finalizar OS** (a bandeira, `Ctrl+F`).

A simulação **não lança nada no financeiro**: é só a combinação. O dinheiro, as parcelas e o estoque só se movimentam ao concluir.

Para concluir, a OS precisa ter:

- pelo menos um **serviço** ou uma **peça**;
- **cliente** e **técnico responsável**;
- a **simulação do acerto** igual ao Valor a Pagar (exceto OS de valor zero e garantia);
- uma **condição de pagamento** cadastrada;
- nenhuma peça **reservada** (com a baixa de estoque pela OS ligada).

Ao concluir, o sistema gera a **venda** da OS (as peças saem do estoque por ela), lança o pagamento combinado e cria as **parcelas a receber** das vendas a prazo, que seguem em [Recebimentos](07-recebimentos.md). A OS passa para **Concluída**. A venda da OS não gera comissão de vendedor nem cashback; a comissão do mecânico sobre o serviço executado entra no [fechamento de comissão](08-contas-a-pagar.md#comissão-do-mecânico).

> ⚠️ O **cheque** da OS não é cadastrado sozinho: cadastre o cheque à mão no sistema.

Se algo der errado ao gerar a venda, nada é gravado e a OS volta para **Em execução**.

## Entregar

Com a OS **Concluída** e o equipamento devolvido ao cliente, clique em **Entregar**. A OS passa para **Entregue**. Isso não mexe no estoque nem no financeiro.

## Cancelar a OS

O botão **Cancelar OS** só existe quando a loja liga a **baixa de estoque pela OS** (veja [Peças da ordem de serviço](12-estoque-e-precos.md#peças-da-ordem-de-serviço)). Serve para OS que ainda não foi concluída (aberta, em execução ou aguardando peça). Se houver peça já baixada, o sistema mostra a lista para você marcar **quais voltam ao estoque**; as que não voltam são registradas como **perda**.

**OS já concluída:** não se cancela a OS, e sim a **venda** que ela gerou, em **Operações > Saídas** ([Cancelar uma venda](06-vendas.md#cancelar-uma-venda)), com as mesmas regras e prazos de qualquer venda. Com a baixa pela OS ligada, a OS volta para **Em execução**; desligada, ela continua **Concluída**.

## Garantia

Quando o serviço precisa ser refeito ou a peça veio com defeito, abra uma **OS de garantia**: é uma OS **sem cobrança**, ligada à original.

1. Abra a OS original (**Concluída** ou **Entregue**) e clique em **Abrir garantia**.
2. Escolha o **motivo** (serviço refeito, peça com defeito ou outro), descreva o problema e marque os serviços e as peças que serão refeitos.
3. O sistema cria a OS nova, com o texto "GARANTIA da OS nº ...". O **Valor a Pagar** fica zero e não há simulação de acerto.
4. Conclua a OS de garantia normalmente: ela gera uma venda de garantia, de valor zero, só para baixar as peças do estoque.

A loja pode definir o prazo da garantia em **Administração > Configuração**, aba **Outras** (dias contados da conclusão da OS original; zero = sem controle).

## Consultar uma OS

Clique na **lupa** (`F1`):

![Pesquisa de OS](img/100-os-lista.png)

Filtre por **número da OS**, **cliente**, **período de entrada** e **situação**, clique em **Pesquisar**, escolha a OS e clique no **lápis** para abrir.

Para ver as OS por período, mecânico, garantias e retrabalho, use **Operações > Ordem Serviço > Relatório administrativo de OS**.

## Mensagens comuns

| Mensagem | O que fazer |
|---|---|
| "Informe o cliente da ordem de serviço." / "Informe a descrição do serviço / problema." | Preencha o campo e salve |
| "Informe o número de série do equipamento." | No cadastro do ativo, informe o número de série (obrigatório para Equipamento e Elétrico/Eletrônico) |
| "É necessário informar o cliente primeiro." | Escolha o cliente antes de procurar o ativo |
| "Salve a OS principal antes de alterar as peças." (ou os serviços) | Salve a OS e depois lance peças e serviços |
| "A OS concluída, entregue ou cancelada não pode alterar peças." | A OS já foi encerrada. Para refazer o serviço, abra uma [garantia](#garantia) |
| "Inclua pelo menos um serviço ou uma peça antes de finalizar a OS." | Lance o que foi feito |
| "Informe o técnico responsável antes de finalizar a OS." | Escolha o técnico (quem tem o papel Mecânico/Técnico) |
| "Há peça reservada nesta OS. Marque como aplicada ... ou exclua antes de concluir." | Marque a peça como aplicada ou exclua |
| "Simule o acerto (forma de pagamento) antes de concluir a OS." | Clique em **Simular acerto** |
| "O acerto simulado é de ... " (diferente do valor) | Simule de novo com o valor atual |
| "Cadastre uma condição de pagamento antes de finalizar a OS." | Cadastre um [parcelamento](05-parcelamentos-e-outros.md#parcelamento) |
| "Somente uma OS aberta, em execução ou aguardando peça pode ser concluída." | A OS já está encerrada ou cancelada |
