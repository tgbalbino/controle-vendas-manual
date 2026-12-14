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

Em **Operações > Estoque > Saldo mensal de estoque**, selecione o **Produto** pelo código, pela descrição, pela referência ou pelo botão **…**. Depois, escolha o depósito, o mês e o ano e clique em **Consultar**. A tela mostra a unidade do produto abaixo da grade. As quantidades seguem a precisão da unidade. Por exemplo, **UN** aparece sem casas decimais e **KG** aparece com três.

![Consulta de saldo mensal com produto de demonstração](img/80-saldo-mensal-estoque.png)

| Coluna | O que mostra |
| --- | --- |
| Saldo inicial | Quantidade que veio do mês anterior. No primeiro mês parcial, é a quantidade registrada quando o histórico começou. |
| Entradas | Tudo que aumentou o estoque no período, inclusive devoluções e correções que aumentaram a quantidade. |
| Saídas | Tudo que reduziu o estoque no período, inclusive estornos de compras e correções que reduziram a quantidade. |
| Saldo final | Quantidade ao fim do mês. No mês atual, vale até o momento da consulta. |

O sistema preenche essas quantidades automaticamente. Em mês sem alterações, saldo inicial e saldo final são iguais, com entradas e saídas em zero. Se uma venda de novembro for cancelada em dezembro, a quantidade volta ao estoque em dezembro. Para clientes que já usavam o ERP, os meses que puderam ser recuperados aparecem com o aviso **Histórico reconstruído e conciliado na migração**. A tela exibe **Sem histórico mensal** quando os registros disponíveis são insuficientes. O mês da migração aparece como **parcial** quando a coleta começa no meio dele.

O servidor confere automaticamente os meses encerrados. Quando a auditoria termina, a consulta informa se o saldo daquele produto e depósito foi conferido ou se encontrou divergência. Administradores com alerta de estoque habilitado no Telegram recebem os avisos da competência.

![Exemplo de mês reconstruído com a auditoria conferida](img/81-saldo-mensal-reconstruido.png)

## Preço por cidade e desconto máximo

Em **Administração > Configuração**, aba **Pedido / Venda Mobile**:

- **Preço por cidade do cliente:** o preço passa a vir da tabela da cidade do cliente. Sem tabela para a cidade, vale a do vendedor e depois a tabela padrão.
- **Tabela de preço por cidade...:** escolha a tabela de cada cidade. Cidades próximas com o mesmo preço podem entrar em uma **região**, e a tabela é escolhida uma vez para a região. A tabela própria da cidade vale mais que a da região.
- **Desconto máximo padrão (%):** maior desconto por item. Vazio significa sem limite. No cadastro do produto, **Desc. máx. (%)** vale no lugar do padrão; `0` não aceita desconto.
- **Servidor recusa acima do máximo:** o pedido do aplicativo com item acima do limite não é aceito e continua pendente no celular até o preço ser corrigido. Marque somente quando todos os vendedores estiverem com o aplicativo atualizado. Desmarcado, o pedido entra e a importação avisa.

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
