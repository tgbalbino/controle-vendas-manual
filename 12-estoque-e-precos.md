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
| Lançamento financeiro avulso | Não muda |
| Peça lançada em ordem de serviço | Não muda até a OS ser concluída. Com a [baixa pela OS](#peças-da-ordem-de-serviço) ligada, baixa na hora |

## Peças da ordem de serviço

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

## Romaneio e estoque

Por padrão o romaneio não mexe no estoque: quem baixa é a venda de cada pedido, quando ela é faturada. A loja pode pedir para o estoque acompanhar a carga do carro: **Administração > Configuração**, aba **Outras**, grupo **Romaneio**, opção **Baixar o estoque na saída e devolver no retorno**.

Antes de ligar, faça um inventário e conclua ou cancele os romaneios que estão em **Saída**: o sistema não deixa ligar enquanto houver algum.

Com a opção ligada:

- Ao **finalizar a saída** do romaneio, tudo o que foi carregado sai do estoque.
- Ao **finalizar o retorno**, o que voltou entra de novo no estoque. Depois disso a quantidade de retorno só muda se o retorno for **estornado**.
- A venda de **pronta entrega** do vendedor, feita no dia do romaneio, é ligada a ele automaticamente e **não baixa o estoque de novo**: a mercadoria já saiu na carga. Entrega futura e venda do depósito continuam baixando normalmente. Produto vendido que não estava na carga também baixa normalmente.
- **Estornar o retorno** tira do estoque o que tinha voltado. **Cancelar o romaneio** devolve a carga. Cancelar o romaneio com venda ligada não cancelada não é permitido: cancele a venda primeiro.
- Cancelar uma venda ligada ao romaneio não devolve a mercadoria ao estoque: ela volta pela contagem do retorno.
- Depois da saída a quantidade carregada não pode ser alterada: cancele o romaneio e faça outro.

O **Rastro do produto** mostra a carga, o retorno e o estorno de cada romaneio. A diferença (carregado menos retornado menos vendido) fica registrada como pendente até alguém explicar o motivo.

## Estoque inicial e acertos

Antes do primeiro dia, o estoque de cada produto precisa ser carregado. Nesta primeira etapa, isso é feito **junto com o suporte**: leve a contagem das prateleiras anotada (produto e quantidade).

Se depois o saldo não bater com a prateleira, anote o produto e a quantidade contada e fale com o suporte. **Não faça uma venda de mentira** para acertar o estoque: ela entra no faturamento e no financeiro.

## Por que o saldo de um produto está assim (administrador)

Em **Estoque > Rastro do produto**, informe o código do produto e clique em **Consultar**. A tela mostra, em ordem, as compras, as vendas e os cancelamentos do produto, com o saldo depois de cada linha. Quando alguém usou **Processar estoque** para corrigir o saldo do produto, a correção também aparece, com o saldo antes, o saldo depois e quem fez. Na última linha aparece o saldo que o sistema guarda; se ele não bater com a soma das linhas, o aviso fica em vermelho na coluna **Divergência**. Linhas de documentos que não deveriam ter mexido no estoque (por exemplo, uma venda que não está finalizada) também ficam em vermelho, com o motivo.

Todo dia de madrugada o sistema confere o estoque de todos os produtos e também alguns cruzamentos entre venda e financeiro (por exemplo, venda cancelada que ainda tem parcela a receber em aberto). Se achar alguma divergência, o administrador vê um aviso no sino (e no Telegram, quando o alerta de estoque está ligado). Clicar no aviso abre **Estoque > Auditoria de integridade**, e o botão **Rastro do produto** dessa tela abre o produto da linha escolhida.
