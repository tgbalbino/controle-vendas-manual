# 12. Estoque e consulta de preço

[Voltar ao índice](README.md)

## Consultar preço e estoque

Menu **Operações > Estoque > Consulta Preço / Estoque de produto**.

![Consulta de produto](img/73-consulta-produto.png)

- Digite o **código** ou parte do **nome**.
- Marque **Inativos** para ver também os produtos desativados.
- A linha em verde indica produto **em promoção**.
- Role a lista para a direita para ver o **estoque** e o **estoque mínimo**.

Teclas, mostradas no rodapé:

| Tecla | Mostra |
|---|---|
| `F1` | Histórico do produto (vendas e entradas) |
| `F2` | Divergências de estoque |
| `F3` | Produtos com estoque mínimo |
| `F4` | Histórico de preço |

A tela também mostra o **custo** do produto. Cuidado ao consultar perto do cliente.

## Consultar saldo mensal de estoque

Em **Operações > Estoque > Saldo mensal de estoque**, escolha o depósito e o intervalo de meses. Para restringir a consulta, selecione um produto, uma categoria ou digite parte do nome. Clique em **Consultar** e expanda um produto para ver os meses.

![Consulta de dois produtos com meses expandidos](img/80-saldo-mensal-estoque.png)

**Entradas** e **Saídas** mostram o que realmente entrou ou saiu em cada operação: faturar uma ordem de serviço ou uma venda ligada ao romaneio, em que a mercadoria já tinha saído, não soma nas duas colunas. Meses gravados antes desta mudança não são recalculados.

A grade mostra a unidade de cada produto. As quantidades seguem a precisão da unidade, por exemplo **UN** sem casas decimais e **KG** com três.

| Coluna | O que mostra |
| --- | --- |
| Saldo inicial | Quantidade que veio do mês anterior. No primeiro mês parcial, é a quantidade registrada quando o histórico começou. |
| Entradas | Tudo que aumentou o estoque no período, inclusive devoluções e correções. |
| Saídas | Tudo que reduziu o estoque no período, inclusive estornos de compras e correções. |
| Saldo final | Quantidade ao fim do mês. No mês atual, vale até a consulta. |

Em mês sem alterações, saldo inicial e saldo final são iguais. Uma venda cancelada em outro mês retorna ao estoque na data do cancelamento. A coluna **Cobertura** informa se o mês é parcial, reconstruído, coberto ou sem histórico. Quando a auditoria do servidor foi executada, a coluna **Auditoria** informa se houve divergência. Administradores com alerta de estoque habilitado no Telegram recebem os avisos da competência.

## Preços

Tabelas de preço, promoção, preço por cidade e desconto máximo estão em [Preços](19-tabelas-de-preco.md).

## O que muda o estoque

| Ação | Estoque |
|---|---|
| Venda **finalizada** | Baixa |
| Venda **cancelada** | Volta |
| Venda apenas **aberta** | Não muda |
| **Baixa de estoque** finalizada (perda, vencimento, avaria) | Baixa |
| Bonificação finalizada | Baixa (não conta como venda nos gráficos nem no fechamento do vendedor) |
| Lançamento financeiro avulso | Não muda |
| Peça lançada em ordem de serviço | Não muda até a OS ser concluída. Com a [baixa pela OS](#peças-da-ordem-de-serviço) ligada, baixa na hora |

**A mesma venda ou compra aberta em dois computadores.** Se em um deles ela for finalizada, cancelada ou excluída, o outro avisa ao salvar ou finalizar e não grava nada. Feche a tela e abra o documento de novo.

## Peças da ordem de serviço

O passo a passo da OS (abrir, ativo do cliente, imprimir a entrada, concluir, garantia) está no [capítulo da Ordem de serviço](23-ordem-de-servico.md). Aqui fica a parte do estoque.

A OS pode ser concluída só com peças, sem serviço.

Na tela da OS, **Iniciar**, **Aguardar peça**, **Entregar** e **Cancelar OS** ficam na barra do alto. **Simular acerto** fica ao lado do **Valor a Pagar**, e o **Relatório de serviços** abre pela setinha do botão de imprimir.

O **Valor a Pagar** da OS é a soma dos serviços e das peças, já com os descontos, e é o valor usado em **Simular acerto** e impresso na OS. Se você mudar serviços ou peças depois de simular, o sistema pede para refazer a simulação antes de concluir. Concluindo sem simular o acerto, a venda é gerada sem parcelas a receber.

Por padrão, a peça lançada na ordem de serviço (OS) só sai do estoque quando a OS é concluída. A loja pode pedir para a peça sair **no momento em que é lançada**: **Administração > Configuração**, aba **Outras**, opção **Baixar estoque ao aplicar a peça na OS**.

Antes de ligar, faça um inventário e conclua ou cancele as OS abertas que têm peças. O sistema não deixa ligar enquanto houver alguma.

Com a opção ligada:

- Ao incluir a peça, deixe marcado **Peça aplicada (sai do estoque)** quando ela já foi usada. Desmarque quando ela ainda vai ser usada ou está aguardando: a peça fica **reservada** e o saldo não muda. A grade de peças mostra a situação na coluna **Estoque**.
- Alterar a quantidade ou excluir a peça acerta o estoque.
- A OS não é concluída com peça reservada: marque como aplicada ou exclua.
- O botão **Cancelar OS** mostra as peças que já saíram. Deixe marcadas as que voltaram para a prateleira; as desmarcadas ficam como perda.
- Cancelar a venda gerada por uma OS **reabre a OS**: as peças continuam fora do estoque e a OS pode ser corrigida e concluída de novo, ou cancelada.

O histórico do produto (`F1` na consulta) e o **Rastro do produto** mostram as peças que saíram por OS.

## Movimentações do estoque

Em **Movimentações do estoque**, no menu de estoque, o administrador vê cada mudança de saldo: data e hora, produto, de onde veio (compra, venda, ordem de serviço, romaneio ou Processar estoque), documento, quantidade, saldo antes e depois e usuário. Filtre pelo código do produto e pelo período.

- O registro não se altera nem se apaga.
- Ele começa na atualização que o instalou, com uma linha de **saldo inicial** para cada produto. O que aconteceu antes continua no **Rastro do produto**.
- **Direto** quer dizer que o saldo mudou sem passar por um documento.

## Romaneio e estoque

Por padrão o romaneio não mexe no estoque: quem baixa é a venda de cada pedido, quando ela é faturada. A loja pode pedir para o estoque acompanhar a carga do carro: **Administração > Configuração**, aba **Outras**, grupo **Romaneio**, opção **Baixar o estoque na saída e devolver no retorno**.

Antes de ligar, faça um inventário e conclua ou cancele os romaneios que estão em **Saída**: o sistema não deixa ligar enquanto houver algum.

Com a opção ligada:

- Ao **finalizar a saída** do romaneio, tudo o que foi carregado sai do estoque.
- Ao **finalizar o retorno**, o que voltou entra de novo no estoque. Depois disso a quantidade de retorno só muda se o retorno for **estornado**.
- Na tela de retorno, a coluna **Máx. a voltar** mostra quanto ainda pode voltar de cada produto (a coluna **Qtd. Venda** só é preenchida depois de consistir).
- O retorno não pode passar do que foi **carregado menos o que já foi vendido** nas vendas ligadas. Se passar, o sistema recusa e informa o produto e o máximo que pode voltar.
- Venda ligada faturada **depois** do retorno baixa do depósito a parte que já tinha voltado.
- A venda de **pronta entrega** do vendedor, feita no dia do romaneio, é ligada a ele automaticamente e **não baixa o estoque de novo**: a mercadoria já saiu na carga. Entrega futura e venda do depósito continuam baixando normalmente. Produto vendido que não estava na carga também baixa normalmente.
- **Estornar o retorno** tira do estoque o que tinha voltado. **Cancelar o romaneio** devolve a carga. Cancelar o romaneio com venda ligada não cancelada não é permitido: cancele a venda primeiro.
- Cancelar uma venda ligada ao romaneio não devolve a mercadoria ao estoque: ela volta pela contagem do retorno.
- Depois da saída a quantidade carregada não pode ser alterada: cancele o romaneio e faça outro.
- **Produto com controle de lote:** a carga sai dos lotes que vencem primeiro, sem perguntar. A venda ligada usa os lotes que estão no carro (o que passar da carga sai do depósito), e o retorno volta para os lotes da carga. Se os lotes liberados não cobrem a quantidade, a saída do romaneio é recusada.

O **Rastro do produto** mostra a carga, o retorno e o estorno de cada romaneio. A diferença (carregado menos retornado menos vendido) fica registrada como pendente até alguém explicar o motivo.

Para explicar, abra o romaneio retornado em **Retorno de romaneio** e clique em **Diferenças**. Marque a linha, escolha o que aconteceu (perda, cobrar do vendedor, erro de contagem, venda ainda não lançada), escreva o motivo e clique em **Registrar este item**. O registro não pode ser alterado e **não muda o estoque**: se a mercadoria for encontrada, acerte o saldo pela contagem.

## Baixa de estoque: perda, vencimento, avaria

Para tirar do estoque um produto que não foi vendido (vencido, quebrado, furtado, consumido na loja ou dado como amostra), use **Operações > Saídas > Outras Saídas**:

1. Clique em **Novo** e, em **Tipo**, escolha **Baixa de estoque**. O campo **Empresa** é a sua própria empresa e o vendedor é o vendedor padrão.
2. Inclua os produtos e as quantidades.
3. Ao salvar, o sistema pede o **motivo** (produto vencido ou estragado, avaria ou quebra, furto ou extravio, consumo interno, doação ou amostra). Sem motivo a baixa não é gravada.
4. Finalize. O estoque baixa na hora e a baixa **não entra** nos números de venda. O motivo sai impresso no campo **Observação** do comprovante.

No **Totalizador de Saídas por tipo**, as baixas aparecem separadas por motivo. O custo das peças perdidas em uma OS é gravado ao marcar a perda. Perdas antigas sem custo registrado aparecem como custo incompleto.

Os motivos podem ser ampliados em **Cadastro > Motivos de estorno**, na rotina *Baixa de estoque*. No relatório de vendas, o filtro **Tipo de saída** tem a opção *Baixa de estoque*.

### Quanto custaram as perdas e bonificações

Em **Relatórios e análises > Saídas por tipo**, informe o período e imprima. Cada tipo (venda, bonificação, ajuste, baixa de estoque...) mostra a quantidade, o valor e o **custo** (quantidade vezes o custo do produto no dia em que o documento foi finalizado). A baixa de estoque aparece uma linha por motivo, e as peças de ordem de serviço cancelada que não voltaram ao estoque entram como *Perda em OS*. Documentos antigos sem custo gravado deixam o tipo marcado como *(custo incompleto)*: o custo mostrado é só o dos documentos que o têm.

### Senha para bonificar ou baixar valores altos

O administrador pode definir, em **Administração > Configuração > aba Administrador**, o campo **Bonificação/baixa com senha a partir de (R$)**. Com valor maior que zero, a bonificação e a baixa de estoque cujo total chegue a esse valor só finalizam depois de informar o **motivo** e a **senha de liberação**; o registro fica na consulta de liberações (tipo *Bonificação ou baixa*). Com **0** (padrão) não pede senha. Bonificar para um cliente **bloqueado** também pede a liberação, como na venda.

### Validade dos produtos e aviso de vencimento

Na compra, ao incluir ou alterar um item, marque **Validade** e informe a data de vencimento do lote (se a data já passou, o sistema pergunta antes de aceitar). A data aparece na coluna **Validade** da lista de itens da compra e também na coluna **Validade** da impressão da compra.

O sino de avisos mostra a linha **Produtos vencendo ou vencidos**. Clique nela para abrir a lista: produto, validade, dias que faltam (negativo = já venceu), quantidade estimada daquele lote e saldo atual. Vencidos aparecem em vermelho e os que vencem em até 7 dias, em laranja. Para tirar do estoque o que venceu, use a baixa de estoque com o motivo de vencimento.

Quantos dias de antecedência avisar fica em **Administração > Configuração do sistema > aba Administrador > Avisar produtos que vencem em (dias)** (padrão 30; 0 desliga o aviso).

**Atenção: é uma estimativa.** O sistema não sabe de qual lote saiu cada venda. Ele considera que o saldo atual é das compras mais recentes e que se vende primeiro o lote mais antigo. Confira as prateleiras antes de dar baixa.

## Transferência para outra empresa

A transferência é lançada em **Operações > Saídas > Outras Saídas**, no **Tipo** **Transferência**, informando a **Filial destino** e os produtos; ao finalizar, o estoque baixa. O tipo só aparece na lista com a opção **Permitir transferências entre empresas** marcada em **Administração > Configuração > aba Vendas** (e é preciso ter o vendedor padrão definido). Antes de ligar, combine com o suporte como a outra empresa vai receber a mercadoria.

## Estoque inicial e acertos

Antes do primeiro dia, o estoque de cada produto precisa ser carregado. Nesta primeira etapa, isso é feito **junto com o suporte**: leve a contagem das prateleiras anotada (produto e quantidade). Não há uma tela separada de saldo inicial: ele é lançado por uma **contagem de estoque**.

Se depois o saldo não bater com a prateleira, anote o produto e a quantidade contada e fale com o suporte. **Não faça uma venda de mentira** para acertar o estoque: ela entra no faturamento e no financeiro.

**O que entra na contagem.** Ao carregar os produtos, entram todos os produtos ativos e também os **inativos que ainda têm saldo** (positivo ou negativo), marcados com **(INATIVO)** antes do nome. Despesas ficam de fora. Para finalizar, informe a quantidade de todos os itens, inclusive a dos inativos; se não há nada na prateleira, informe **0**.

**Contar só uma parte do estoque.** Ao clicar em **Produtos**, deixe **Todos os produtos** marcado ou desmarque e escolha as **categorias** que vai contar; **(sem categoria)** reúne os produtos que não têm categoria. A linha acima da grade mostra as categorias da contagem. Enquanto a contagem estiver aberta, clique em **Produtos** de novo para mudar a escolha: o que você já contou continua na lista e o que ainda não foi contado, das categorias desmarcadas, sai. Depois de mudar a lista, clique em **Carregar Saldos** outra vez. O ajuste de estoque vale só para os produtos da lista; os outros não mudam.

**Contagem cega.** Ao criar a contagem (botão **+**), o sistema pergunta **Fazer contagem cega?**. Respondendo **Sim**, o saldo do sistema não aparece para quem está contando (nem na grade, nem na contagem por lote, nem no aviso de movimento). Os saldos, as sobras e as faltas aparecem depois de finalizada. A escolha não pode ser mudada depois. Ela vale para a tela de contagem: quem tem acesso à consulta de produtos continua vendo o estoque por lá.

**Lista para anotar na prateleira.** A *Listagem de Produto para Conferência* traz os mesmos produtos da contagem: ativos e inativos com saldo (marcados com **(INATIVO)**), sem despesas.

**Se o estoque mudar no meio da contagem.** Ao finalizar, o sistema avisa quais produtos tiveram movimento (venda, compra ou outro) desde que o saldo foi carregado e oferece **recarregar o saldo**, mantendo o que você contou. Antes de finalizar de novo, confira: a quantidade contada deve ser a que está na prateleira agora. Se a venda ou a compra foi feita **depois** de você contar aquele produto, corrija a quantidade.

**Sobras e faltas de uma contagem.** Na aba **Listagem** da contagem, selecione uma contagem finalizada e clique em **Ver sobras e faltas da contagem selecionada...** (ou dê dois cliques na linha). A janela mostra o saldo que o sistema tinha, o contado, a sobra e a falta de cada produto. Desmarque **Mostrar somente itens com diferença** para ver todos, e use **Imprimir** para a lista em papel.

**Finalizar não tem volta.** O sistema pede confirmação e a resposta já vem em **Não**: um **Enter** a mais não finaliza a contagem.

**Contagem finalizada não se altera nem se apaga.** Se uma quantidade saiu errada, faça uma nova contagem. Se duas estações estiverem com a mesma contagem aberta e uma delas finalizar, a outra avisa e atualiza a tela na próxima ação.

## Processar estoque (saldo diferente dos documentos)

Em **Consultar preço e estoque**, a tecla **F2** lista os produtos cujo saldo é diferente da conta das entradas e saídas registradas. O botão **Processar estoque** regrava o saldo desses produtos por essa conta. Antes de gravar, o sistema mostra quantos produtos vão mudar e quantos ficarão negativos; a resposta já vem em **Não**.

**Cuidado** quando o saldo veio de outro sistema ou foi acertado sem documento: esse valor se perde. Nesse caso, faça uma **contagem de estoque**.

## Por que o saldo de um produto está assim (administrador)

Em **Estoque > Rastro do produto**, informe o código do produto e clique em **Consultar**. A tela mostra, em ordem, as compras, as vendas e os cancelamentos do produto, com o saldo depois de cada linha. Saídas que não são venda (bonificação, ajuste, baixa de estoque) aparecem com o nome do tipo na descrição, como "Baixa de estoque 124". Quando alguém usou **Processar estoque** para corrigir o saldo do produto, a correção também aparece, com o saldo antes, o saldo depois e quem fez. Na última linha aparece o saldo que o sistema guarda; se ele não bater com a soma das linhas, o aviso fica em vermelho na coluna **Divergência**. Linhas de documentos que não deveriam ter mexido no estoque (por exemplo, uma venda que não está finalizada) também ficam em vermelho, com o motivo.

Todo dia de madrugada o sistema confere o estoque de todos os produtos e também alguns cruzamentos entre venda e financeiro (por exemplo, venda cancelada que ainda tem parcela a receber em aberto). Se achar alguma divergência, o administrador vê um aviso no sino (e no Telegram, quando o alerta de estoque está ligado). Clicar no aviso abre **Estoque > Auditoria de integridade**, e o botão **Rastro do produto** dessa tela abre o produto da linha escolhida.

A auditoria também aponta compra em que o item e a entrada no estoque não batem, romaneio cuja carga ou retorno ficou sem movimento e saldo alterado sem documento nos últimos 7 dias, mesmo que o valor tenha sido devolvido depois. Aponta também compra cuja quantidade em estoque não bate com a quantidade comprada vezes o fator, e linha de estoque de um produto que não existe. Item de compra finalizada não se altera: para corrigir, use o estorno (dentro do prazo) ou a devolução.

O rastro também mostra, com o próprio nome:

- **Ajuste de contagem:** a sobra ou a falta lançada por uma contagem, com o número dela (não aparece como compra ou venda).
- **Contagem de estoque:** o saldo antes e depois de cada contagem, inclusive de produto com lote.
- **Direto:** quando o saldo foi alterado sem documento, com a data, quem fez e de quanto para quanto. A linha fica em vermelho.
- **Diferença de romaneio:** o que saiu na carga e não voltou nem foi vendido. Fica em vermelho até ser explicado no romaneio; depois continua na lista, com o motivo. Não lance uma baixa para essa falta: a carga já saiu do estoque.

### Data de corte: histórico que veio de outro sistema

Uma base trazida de outro sistema costuma ter documentos antigos sem movimento de estoque, e a conferência os acusaria todo dia. Na tela **Estoque > Auditoria de integridade**, o botão **Data de corte** permite informar uma data (em geral, o dia em que o sistema passou a ser usado). Os problemas em documentos anteriores a ela deixam de contar como divergência e aparecem só na linha **39**, como informativo. Deixe o campo em branco para voltar a contar tudo.

A data não muda o estoque nem apaga documentos, e não vale para a conferência do saldo atual: saldo errado se acerta com uma **contagem**. O **Rastro do produto** continua mostrando o histórico inteiro.

### Quando a contagem não bate: a aba Pendências

Antes de ajustar o estoque de um produto, abra o **Rastro do produto** e clique na aba **Pendências**. Ela lista os documentos ainda em andamento com o produto, e a coluna **Efeito no físico** diz para que lado cada um pode explicar a diferença:

- **Se já chegou: físico maior**: compra ou devolução lançada e não finalizada.
- **Se já saiu: físico menor**: venda aberta, venda suspensa no PDV, pedido não faturado, peça de ordem de serviço ainda não baixada e romaneio cuja carga ainda não baixou o estoque.
- **Já baixado. Se não saiu: físico maior**: peça já baixada pela ordem de serviço e venda para entrega dos últimos 7 dias (o sistema não confirma a entrega).
- **Na rua. Se já voltou: físico maior**: romaneio com a carga fora e ainda sem retorno lançado.

A contagem de estoque aberta e a venda que já faz parte de um romaneio ou de uma ordem de serviço aparecem sem efeito, só para informação. Documentos antigos esquecidos em aberto também aparecem: finalize ou cancele o que não vale mais.

### Conferir a partir da última contagem

A aba **Desde a contagem** do **Rastro do produto** parte do que foi contado na última contagem finalizada do produto e soma cada movimento feito depois: entradas, saídas, cancelamentos, ordem de serviço, romaneio e alterações diretas. A coluna **Deveria haver** mostra o saldo esperado após cada linha, e o rodapé resume quanto foi contado, quanto deveria haver hoje e quanto o sistema tem.

1. Abra a aba e conte o produto de novo.
2. Se o físico for diferente do que **deveria haver**, confira as linhas da lista contra os papéis e veja a aba **Pendências**.
3. Se o rodapé apontar diferença entre o que deveria haver e o sistema, veja as linhas **Durante a contagem**: são movimentos feitos enquanto a contagem estava aberta.

Contagens anteriores à instalação do registro de movimentações não servem de ponto de partida: faça uma nova contagem.

## Lotes e validade

Produtos com controle de lotes seguem as regras de [Lote e validade](25-lote-e-validade.md). Confira as quantidades e a validade antes de finalizar.
