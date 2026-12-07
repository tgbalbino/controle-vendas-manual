# 2. Regras de ouro dos cadastros

[Voltar ao índice](README.md)

O cadastro é a **identidade** de uma pessoa, de um produto ou de uma condição de pagamento. Vendas, parcelas e pagamentos antigos continuam ligados a ele **para sempre**. Quem muda o cadastro muda também a forma como o passado aparece.

## Regra 1: nunca reaproveite um cadastro

> **Exemplo.** O cliente **José da Silva** faleceu, ou parou de comprar. Chega um cliente novo, o Pedro.
>
> ❌ **Errado:** abrir o cadastro do José, trocar o nome para "Pedro", trocar CPF, telefone e endereço.
>
> ✅ **Certo:** deixar o José como está (desativado) e **criar um cadastro novo** para o Pedro.

Se o cadastro do José virar Pedro:

- as compras antigas do José passam a aparecer **em nome do Pedro**;
- as parcelas que o José ainda deve passam a ser **cobradas do Pedro**;
- o limite de crédito e o histórico se misturam;
- não há botão para "separar" de volta.

O mesmo vale para os outros cadastros:

| Cadastro | ❌ Não faça | ✅ Faça |
|---|---|---|
| **Produto** | Transformar "Café 500g" em "Açúcar 5kg" porque o café saiu de linha | Desativar o café e cadastrar o açúcar |
| **Produto** que mudou de embalagem | Trocar "500g" por "400g" no mesmo código | Cadastrar o produto de 400g e desativar o de 500g |
| **Vendedor** que saiu | Colocar o nome do substituto no mesmo cadastro | Desativar o antigo e criar o novo |
| **Usuário** de quem saiu | Trocar o nome para o do substituto | [Desativar e criar outro](10-usuarios.md) |
| **Fornecedor** | Trocar nome e CNPJ por outra empresa | Criar outro fornecedor |
| **Parcelamento** | Mudar "30 dias" para "3 vezes" | Criar outro e inativar o antigo |
| **Categoria** | Renomear "Mercearia" para "Limpeza" | Criar a categoria nova |

## Regra 2: o que pode ser alterado à vontade

Alterar é para **manter correto o mesmo cadastro**:

- corrigir erro de digitação no nome, CPF ou descrição;
- atualizar telefone, e-mail e endereço de quem se mudou;
- mudar o limite de crédito e o dia de pagamento;
- **mudar o preço** do produto (o sistema guarda o histórico de preço);
- atualizar o nome de quem mudou de nome (é a mesma pessoa).

A pergunta que resolve: **"depois da mudança, continua sendo a mesma pessoa ou o mesmo produto?"** Se sim, altere. Se não, cadastre outro.

## Regra 3: excluir só o que nunca foi usado

Excluir serve para **cadastro feito por engano** e que nunca entrou em venda, parcela ou conta.

Se o cadastro já tem história, o sistema recusa:

![Cliente com vendas não pode ser excluído](img/14-pessoa-nao-exclui.png)

![Produto usado não pode ser excluído](img/17-produto-nao-exclui.png)

Isso não é defeito: é a proteção do histórico. Não peça para "apagar pelo banco".

## Regra 4: deixou de usar? Desative

| Cadastro | Como desativar | Efeito |
|---|---|---|
| Vendedor | Desmarcar **Ativo** | Não pode mais ser escolhido na venda |
| Parcelamento | Situação **Inativo** | Sai da lista de parcelamentos da venda |
| Conta recorrente | Desmarcar **Ativo** | Deixa de gerar títulos |
| Cliente | Desmarcar **Ativo** | Fica marcado como fora de uso (veja o aviso abaixo) |
| Produto | Desmarcar **Ativo** | Fica marcado como fora de uso (veja o aviso abaixo) |

> ℹ️ **Cliente e produto desativados não entram na venda:** o sistema avisa e não deixa continuar. Um rascunho que já os tinha só pode ser salvo depois de reativar o cadastro ou trocar o cliente e o produto. Para exigir autorização de um cliente que continua ativo, use **Bloqueado**.

![Situação de crédito e Ativo no cadastro da pessoa](img/13-pessoa-ativo-bloqueado.png)

1. **Situação (crédito):** *Bloqueado* faz a venda pedir motivo e senha de liberação.
2. **Ativo:** desmarque quando a pessoa deixar de ser usada. Marque de novo para reativar.

### Cliente falecido ou que parou de comprar

1. **Não exclua e não renomeie.**
2. Desmarque **Ativo**.
3. Marque **Bloqueado**.
4. Anote o motivo na aba **Observações** (por exemplo, "Falecido em 03/2027. Tratar parcelas com a família.").
5. As parcelas em aberto continuam no [contas a receber](07-recebimentos.md).

Se o cliente voltar, basta reativar: o histórico estará lá.

## Regra 5: não cadastre duas vezes

Antes de clicar em **Novo**, **pesquise** pelo nome e pelo CPF/CNPJ. Cadastro duplicado divide o histórico e o limite de crédito em dois.

## Cadastros do próprio sistema

O cliente **CONSUMIDOR FINAL** serve para quem compra sem se identificar. Não renomeie, não exclua e não coloque dados de uma pessoa nele. Venda a prazo deve ser feita no cadastro da própria pessoa.
