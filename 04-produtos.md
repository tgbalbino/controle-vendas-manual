# 4. Produtos e categorias

[Voltar ao índice](README.md)

## Categorias de produto

Menu **Cadastros > Produto > Categoria**. Crie primeiro as categorias (por exemplo, Mercearia e Limpeza). Elas organizam as consultas e os relatórios. Prefira poucas categorias claras.

![Categorias de produto](img/18-categoria-produto.png)

A categoria não tem opção de desativar. Corrija erros de escrita, mas **não troque o significado** de uma categoria já usada.

## Produtos

Menu **Cadastros > Produto > Produtos** (atalho `F2`).

![Lista de produtos](img/15-produto-lista.png)

### Cadastrar

1. Pesquise antes, para não duplicar.
2. Clique em **Novo**.

![Cadastro de produto](img/16-produto-cadastro.png)

| Campo | O que informar |
|---|---|
| Código Livre | Código seu, se a loja usar (opcional) |
| Cód. Barras | O código impresso na embalagem |
| Descrição | Nome completo, com marca e tamanho: "CAFE TORRADO 500G" |
| UN Compra / UN Venda | Unidade (UN, KG, L...) |
| Preço de compra | Quanto você paga |
| Categoria | A categoria do produto |
| Preço à vista / a prazo | Preço de venda |
| Estoque mínimo | Quantidade que serve de alerta de reposição |

3. Clique em **Salvar**.

Há um botão de **copiar** na tela de produtos, útil para cadastrar uma variação (outro tamanho ou sabor). Revise descrição, código de barras e preço da cópia.

### Preços

Mudar o preço é normal: altere no próprio produto. As vendas já feitas **continuam com o preço antigo**, e a aba **Histórico de Preço** mostra as mudanças.

Ao mudar o preço, a **tabela padrão** muda junto se o preço dela era igual ao do produto. As outras tabelas não mudam. Veja [Preços](19-tabelas-de-preco.md#a-tabela-padrão).

### Estoque

Cada venda finalizada **baixa o estoque**. Como a entrada de mercadoria não faz parte desta primeira etapa, combine com o suporte como será feito o estoque inicial. Veja [Estoque e consulta de preço](12-estoque-e-precos.md).

### Produto que saiu de linha

Desmarque **Ativo**. Não transforme o cadastro em outro produto. O produto desativado não pode mais ser incluído em uma venda.
