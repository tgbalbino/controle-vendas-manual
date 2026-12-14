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

## Preço por cidade e desconto máximo

Em **Administração > Configuração**, aba **Pedido / Venda Mobile**:

- **Preço por cidade do cliente:** o preço passa a vir da tabela da cidade do cliente. Sem tabela para a cidade, vale a do vendedor e depois a tabela padrão.
- **Desconto máximo padrão (%):** maior desconto por item. Vazio significa sem limite. No cadastro do produto, **Desc. máx. (%)** vale no lugar do padrão; `0` não aceita desconto.
- **Servidor recusa acima do máximo:** o pedido do aplicativo com item acima do limite não é aceito e continua pendente no celular até o preço ser corrigido. Marque somente quando todos os vendedores estiverem com o aplicativo atualizado. Desmarcado, o pedido entra e a importação avisa.

A tabela de cada cidade é escolhida em **Cadastros > Preços > Preço por cidade e região**. Cidades próximas com o mesmo preço podem entrar em uma **região** (cadastrada em **Cadastros > Região**), e a tabela é escolhida uma vez para a região:

1. Com **Por cidade** marcado, escolha a **Região**, marque as cidades na lista (Ctrl ou Shift para várias) e clique em **Vincular à região**.
2. Marque **Por região (grupo de cidades)**, marque a região, escolha a **Tabela de preço** e clique em **Aplicar às marcadas**.

Para uma cidade com preço próprio, deixe **Por cidade** marcado, marque a cidade, escolha a tabela e aplique. A tabela própria da cidade vale mais que a da região.

Depois de mudar essas opções, envie os dados para o aplicativo e peça para os vendedores sincronizarem.

Na venda e no orçamento, o sistema sugere o preço da tabela da cidade do cliente ao escolher o produto. A promoção vigente continua valendo. A liberação de um desconto acima do máximo está em [Vendas](06-vendas.md#desconto-acima-do-máximo).

## O que muda o estoque

| Ação | Estoque |
|---|---|
| Venda **finalizada** | Baixa |
| Venda **cancelada** | Volta |
| Venda apenas **aberta** | Não muda |
| Lançamento financeiro avulso | Não muda |

## Estoque inicial e acertos

Antes do primeiro dia, o estoque de cada produto precisa ser carregado. Nesta primeira etapa, isso é feito **junto com o suporte**: leve a contagem das prateleiras anotada (produto e quantidade).

Se depois o saldo não bater com a prateleira, anote o produto e a quantidade contada e fale com o suporte. **Não faça uma venda de mentira** para acertar o estoque: ela entra no faturamento e no financeiro.

## Por que o saldo de um produto está assim (administrador)

Em **Estoque > Rastro do produto**, informe o código do produto e clique em **Consultar**. A tela mostra, em ordem, as compras, as vendas e os cancelamentos do produto, com o saldo depois de cada linha. Quando alguém usou **Processar estoque** para corrigir o saldo do produto, a correção também aparece, com o saldo antes, o saldo depois e quem fez. Na última linha aparece o saldo que o sistema guarda; se ele não bater com a soma das linhas, o aviso fica em vermelho na coluna **Divergência**. Linhas de documentos que não deveriam ter mexido no estoque (por exemplo, uma venda que não está finalizada) também ficam em vermelho, com o motivo.

Todo dia de madrugada o sistema confere o estoque de todos os produtos e também alguns cruzamentos entre venda e financeiro (por exemplo, venda cancelada que ainda tem parcela a receber em aberto). Se achar alguma divergência, o administrador vê um aviso no sino (e no Telegram, quando o alerta de estoque está ligado). Clicar no aviso abre **Estoque > Auditoria de integridade**, e o botão **Rastro do produto** dessa tela abre o produto da linha escolhida.
