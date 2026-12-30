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
| Cód. Barras | O código impresso na embalagem (8, 12, 13 ou 14 dígitos). Para emitir NF-e ele precisa estar correto: se o produto não tem código de barras, deixe em branco, pois um código interno aqui faz a nota ser recusada. O sistema confere o número quando ele é digitado ou alterado e não grava um código inválido; para código interno, use o **Código livre**. Se outro produto já usa o mesmo número (ex.: sabores com o mesmo código), o sistema avisa e pergunta se deve salvar; no PDV e no aplicativo, a leitura mostra a lista para escolher |
| Descrição | Nome completo, com marca e tamanho: "CAFE TORRADO 500G" |
| UN Compra / UN Venda | Unidade, escolhida na lista (padrão fiscal: UN, KG, G, L, ML, M, CX, PC, FD, DZ, TON, PAR, PCT..., com até 6 letras). Depois que o produto movimenta o estoque, a **UN Venda fica travada**, porque o saldo e o histórico estão nessa unidade; se ela foi cadastrada errada, cadastre um produto novo. Uma unidade antiga fora do padrão continua aparecendo e pode ser trocada por uma da lista |
| Preço de compra | Quanto você paga |
| Peso líquido / Peso bruto | Peso de **uma unidade de venda**, em kg: o líquido é o produto sem embalagem e o bruto, com embalagem (o bruto não pode ser menor que o líquido). Passe o mouse sobre o campo para ver a explicação. Esses pesos serão a base do peso da NF-e e da carga do MDF-e |
| Categoria | A categoria do produto |
| Preço à vista / a prazo | Preço de venda |
| Estoque mínimo | Quantidade que serve de alerta de reposição |

**Filtros prontos:** ao lado de **Filtros**, o botão **Rápidos** abre uma lista com **Sem peso (revenda)**, **Sem peso bruto**, **Peso suspeito**, **Abaixo do estoque mínimo** e **Inativos**. Escolha um e a lista mostra só esses produtos (a barra de baixo diz qual filtro está ligado); **Mostrar todos** volta à lista normal.

**Lista em papel dos produtos sem peso:** no mesmo botão **Rápidos**, a opção **Imprimir lista de peso** tem **Sem peso (revenda)**, **Sem peso bruto** e **Peso suspeito**. Escolha uma e o sistema mostra a prévia (ou manda para a impressora, conforme a configuração de impressão): código, produto, categoria, unidade e os pesos, com o total de produtos no alto de cada página. A lista impressa traz os mesmos produtos que a tela mostra com aquele filtro.

**Montar o seu próprio filtro de peso:** em **Filtros**, escolha **Sem peso (revenda)**, **Sem peso bruto** ou **Peso suspeito** e marque **Sim**. "Sem peso" vale só para produto de revenda; "suspeito" é peso acima de 1.000 kg ou bruto menor que o líquido.

3. Clique em **Salvar**.

Se o **Preço à vista** ficar em 0,00, o sistema pergunta **Salvar o produto assim mesmo?** antes de gravar. Responda **Não** para informar o preço.

Há um botão de **copiar** na tela de produtos, útil para cadastrar uma variação (outro tamanho ou sabor). Revise descrição, código de barras e preço da cópia.

### Preços

Mudar o preço é normal: altere no próprio produto. As vendas já feitas **continuam com o preço antigo**, e a aba **Histórico de Preço** mostra as mudanças.

Ao mudar o preço, a **tabela padrão** muda junto se o preço dela era igual ao do produto. As outras tabelas não mudam. Veja [Preços](19-tabelas-de-preco.md#a-tabela-padrão).

### Estoque

Cada venda finalizada **baixa o estoque**. Como a entrada de mercadoria não faz parte desta primeira etapa, combine com o suporte como será feito o estoque inicial. Veja [Estoque e consulta de preço](12-estoque-e-precos.md).

### Produto que saiu de linha

Desmarque **Ativo**. Não transforme o cadastro em outro produto. O produto desativado não pode mais ser incluído em uma venda.

### Fotos do produto

No cadastro, ao **Alterar** o produto, abra a aba **Fotos**. Cada produto pode ter até 8 fotos.

- **Adicionar fotos** escolhe um ou mais arquivos (JPG, PNG, BMP ou GIF); **Colar** usa uma imagem copiada, por exemplo do WhatsApp Web. O sistema reduz a foto sozinho e recusa a repetida.
- **Principal** marca a foto que aparece no catálogo; as setas mudam a ordem; **Remover** apaga a foto escolhida.
- **Ver fotos** abre o carrossel: setas passam a foto, ↑ ↓ trocam de produto, **Espaço** liga a apresentação automática, **F11** ou duplo clique usa a tela cheia, **P** mostra ou esconde o preço e **Esc** fecha. Na consulta de produtos, o botão do olho percorre a lista que está filtrada na tela.

### Catálogo de produtos

Em **Relatórios e análises > Catálogo de produtos**, escolha os filtros (categoria, busca, só com foto, só com estoque, inativos), a **tabela de preço** da hora (ou sem preço), quantos produtos por página (2, 4, 6 ou 9) e a ordem. **Visualizar** mostra a prévia e permite imprimir; **Salvar PDF** grava o arquivo para enviar ao cliente; **Ver fotos** abre o carrossel com os mesmos filtros e a mesma tabela de preço.

Desmarque **Imprimir foto** para um catálogo só com os dados; nesse caso o filtro **Só produtos com foto** fica desligado.

Em **Código no produto**, escolha **QR Code**, **Código de barras** ou os dois. Com 2 ou 4 produtos por página eles saem ao lado da foto; com 6 ou 9, embaixo.

- O **QR Code** identifica o produto pelo número do cadastro.
- O **Código de barras** é o campo **Cód. barras** do produto. Quem não tem esse campo preenchido sai sem as barras, e a tela informa quantos são.

Antes de distribuir, imprima uma página e confira a leitura no tamanho escolhido.

Para mandar pelo **WhatsApp**, informe o telefone com DDD (opcional) e clique em **WhatsApp**: o sistema gera o PDF, copia o arquivo e abre o WhatsApp. Na conversa, use **Ctrl+V** para anexar o PDF e envie.
