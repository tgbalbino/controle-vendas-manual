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
