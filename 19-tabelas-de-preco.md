# 19. Preços: tabelas, promoção e desconto

[Voltar ao índice](README.md)

**Neste capítulo:** [qual preço vale](#qual-preço-vale) · [tabelas de preço](#tabelas-de-preço) · [preço por cidade e região](#preço-por-cidade-e-região) · [preço promocional](#preço-promocional) · [ajuste em lote](#ajuste-de-preço-em-lote) · [histórico](#histórico-de-preço) · [configurações](#configurações-de-preço)

Tudo sobre preço fica em **Cadastros > Preços**.

![Menu de preços](img/90-precos-menu.png)

## Qual preço vale

Todo produto tem o **preço à vista** e o **preço a prazo** no próprio cadastro (veja [Produtos](04-produtos.md#preços)). As tabelas, a promoção e o preço por cidade são usados assim:

**Na venda e no orçamento, no computador**, o sistema sugere:

1. o **preço à vista do produto**;
2. se o [preço por cidade](#preço-por-cidade-e-região) estiver ligado e a cidade do cliente (ou a região dela) tiver uma tabela com o produto, o **preço à vista dessa tabela**;
3. se houver [promoção](#preço-promocional) válida para o produto, o **preço promocional**, que vale acima dos dois anteriores.

No computador, a tabela do vendedor e a tabela padrão **não** mudam o preço sugerido.

**No aplicativo dos vendedores**, o preço vem de uma tabela, nesta ordem:

1. a tabela própria da **cidade** do cliente;
2. a tabela da **região** da cidade;
3. a tabela do **vendedor**;
4. a **tabela padrão**.

As duas primeiras e a tabela padrão só valem com o preço por cidade ligado. Com ele desligado, o aplicativo usa a tabela do vendedor e, sem ela, o preço do cadastro do produto. Produto que não está na tabela escolhida também usa o preço do cadastro. A promoção aparece por cima, e o vendedor escolhe entre o preço promocional, o à vista e o a prazo.

## Tabelas de preço

Uma **tabela de preço** é uma lista com outros preços para os mesmos produtos: por exemplo, "INTERIOR" ou "ATACADO".

### Criar uma tabela

Em **Cadastros > Preços > Tabelas de preço**, clique em **Novo** (`+`), dê um nome e salve.

![Lista de tabelas de preço](img/91-tabela-preco-lista.png)

A coluna **Usada em** mostra onde cada tabela vale: se é a padrão, quais regiões e cidades a usam e quantos vendedores.

A tabela nova nasce **vazia**. Para colocar produtos nela, veja [Incluir e tirar produtos](#incluir-e-tirar-produtos).

### Mudar preços na própria tabela

1. Na lista de tabelas, marque a tabela e clique em **Editar** (lápis).
2. Clique no preço (**Pr. a Vista** ou **Pr. a Prazo**) e digite o novo valor. Pode mudar vários.
3. Clique em **Salvar** (`✓`). Para desistir do que digitou, clique em **Cancelar** (`X`).

![Preços da tabela](img/101-tabela-preco-grade.png)

O administrador vê também o **Custo** (preço de compra) e a **Margem %** sobre o preço à vista, com o preço abaixo do custo em vermelho. Preço negativo não é aceito.

Para achar um produto, digite parte do nome ou da referência em **Nome ou referência**, ou escolha uma ou mais **categorias** (clique no campo ou em **...**, marque as categorias e confirme em **OK**; **Nenhuma** volta a mostrar todas).

### Mudar vários preços de uma vez

1. Na aba **Produtos**, se quiser mexer só em alguns, use a busca e a categoria, ou marque as linhas (`Ctrl` + clique, ou `Shift` + setas).
2. Clique em **Alterar preços...**.
3. Escolha:
   - **Aplicar em:** todos os mostrados ou só os marcados.
   - **Preço a mudar:** à vista, a prazo ou os dois.
   - **Calcular a partir de:** o preço atual da tabela, o preço do cadastro do produto ou o custo (só o administrador).
   - **Percentual (%):** `10` aumenta 10%; `-5` baixa 5%. Calculando pelo custo, é a margem sobre o custo.
   - **Arredondamento:** ao centavo, para cima de 0,05 / 0,10 / 0,50 / 1,00, ou terminando em ,90 ou ,99.
   - **A prazo = novo à vista mais (%):** calcula o preço a prazo a partir do novo preço à vista.
4. Confira a lista, que mostra o preço de antes e o novo, e clique em **Aplicar**.
5. Os preços vão para a grade. Clique em **Salvar** (`✓`) para gravar, ou em **Cancelar** (`X`) para desistir.

![Janela Alterar preços](img/103-tabela-preco-alterar-precos.png)

Produto sem custo (ou sem preço) no que foi escolhido em **Calcular a partir de** fica como está; a janela avisa quantos são.

### Incluir e tirar produtos

Na aba **Produtos**:

- **Adicionar produto...**: escolha um ou vários (`Ctrl` ou `Shift`); entram com o preço do cadastro.
- **Adicionar todos**: entram todos os produtos ativos que ainda não estão na tabela, com o preço do cadastro.
- **Copiar de tabela...**: entram os produtos de outra tabela, com os preços dela. Os que já estavam não mudam. É o jeito de criar uma tabela parecida com outra: crie, salve, abra, copie e reajuste.
- **Remover**: tira da tabela o produto da linha atual, ou os marcados.

Nada é gravado antes do **Salvar** (`✓`). Uma tabela nova precisa ser salva antes de receber produtos.

O produto removido também sai do aplicativo dos vendedores: depois de salvar, **envie os dados para o aplicativo** e peça que os vendedores sincronizem. O aplicativo desatualizado continua com o preço antigo.

### Ver e mudar onde a tabela é usada

1. Na lista de tabelas, marque a tabela e clique em **Editar** (lápis).
2. Abra a aba **Onde é usada**. Ela lista as regiões e cidades ligadas à tabela e quantos clientes ativos há em cada uma.
3. Use os botões:
   - **Adicionar região** ou **Adicionar cidade**: escolha na lista (`Ctrl` ou `Shift` marcam várias). A lista de cidades mostra as que têm clientes; digite o começo do nome para achar outra. Se a escolhida já usa outra tabela, o sistema pergunta antes de passar para esta.
   - **Trocar de tabela**: passa a linha marcada para outra tabela.
   - **Remover**: a região ou cidade deixa de ter tabela.
4. Clique em **Salvar** (`✓`). Até lá nada é gravado, e **Cancelar** (`X`) desiste.

![Aba Onde é usada](img/102-tabela-preco-onde-usada.png)

Uma tabela nova precisa ser salva antes de receber regiões e cidades. Elas só valem com o [preço por cidade](#preço-por-cidade-e-região) ligado; a tela avisa quando está desligado. Para colocar cidades dentro de uma região, continue usando a janela [Preço por cidade e região](#preço-por-cidade-e-região).

### Colocar um produto em tabelas pelo cadastro

1. Abra o produto em **Cadastros > Produto** e clique na aba **Tabela de Preços**.
2. Clique em `+`.
3. Na coluna **Cód. Tab. Preço**, clique em `...`, marque a tabela e clique na seta para voltar.
4. Digite o **Preço a vista** e o **Preço a prazo**.
5. Salve o produto (`✓`).

![Aba Tabela de Preços do produto](img/92-produto-tabela-precos.png)

Para mudar o preço, digite o novo valor na linha e salve. A lixeira tira o produto daquela tabela.

### A tabela padrão

A **tabela padrão** é escolhida nas [configurações](#configurações-de-preço). Um produto **novo** entra nela sozinho, com os preços do cadastro.

Quando você muda o preço no cadastro do produto ou pelo [ajuste em lote](#ajuste-de-preço-em-lote) (aba **Preço Padrão**), a tabela padrão **muda junto** se o preço dela era igual ao preço anterior do produto. O à vista e o a prazo são conferidos separadamente.

> **Atenção:** se o preço na tabela padrão for diferente do preço do produto, ele é mantido: acerte na aba **Tabela de Preços**. As outras tabelas não mudam sozinhas.

### Tabela do vendedor

No cadastro da pessoa, aba **Vendedor**, o campo **Tabela de preço** define a tabela que o aplicativo usa para aquele vendedor. Sem ela, o aplicativo usa o preço do cadastro do produto ou, com o [preço por cidade](#preço-por-cidade-e-região) ligado, a tabela padrão.

## Preço por cidade e região

Com o **preço por cidade** ligado nas [configurações](#configurações-de-preço), o preço passa a depender da cidade do cadastro do cliente. Sem tabela para a cidade, vale a regra de [qual preço vale](#qual-preço-vale).

Antes de começar, crie as tabelas, coloque os produtos nelas e confira a cidade dos clientes. Abra **Cadastros > Preços > Preço por cidade e região**. Para mexer nas cidades e regiões de **uma** tabela só, também dá pela aba [Onde é usada](#ver-e-mudar-onde-a-tabela-é-usada).

### Tabela própria de uma cidade

1. Deixe **Por cidade** marcado.
2. Marque a cidade na lista (`Ctrl` ou `Shift` para várias).
3. Escolha a **Tabela de preço** e clique em **Aplicar às marcadas**.

A lista mostra as cidades que têm clientes. Para ver as outras, marque **Mostrar também cidades sem clientes e sem tabela**.

### Várias cidades com o mesmo preço (região)

Cadastre a região em **Cadastros > Região**. Depois:

1. Com **Por cidade** marcado, escolha a **Região**, marque as cidades e clique em **Vincular à região**.

![Cidades vinculadas a uma região](img/93-preco-cidade.png)

2. Marque **Por região (grupo de cidades)**, marque a região, escolha a **Tabela de preço** e clique em **Aplicar às marcadas**.

![Tabela da região](img/94-preco-regiao.png)

A tabela própria de uma cidade vale mais que a da região. **Remover a tabela** desfaz a escolha, e **Desvincular** tira a cidade da região.

Na venda para um cliente de cidade dessa região, o preço da tabela já aparece no item. No exemplo, o arroz custa 31,39 no cadastro e 33,90 na tabela da região:

![Preço da região na venda](img/99-venda-preco-regiao.png)

Depois de mudar tabelas ou cidades, envie os dados para o aplicativo e peça aos vendedores que sincronizem.

## Preço promocional

Preço com **data para começar e terminar**. Em **Cadastros > Preços > Preço promocional**, clique em **Novo**:

1. Dê um **Nome** e deixe **Ativo** marcado.
2. Em **Aplicar em**, escolha **Produtos específicos** ou **Categoria inteira**.
3. Informe a **Data Início** e a **Data Fim**.
4. Escolha o tipo: **Percentual (%)** de desconto, ou **Valor Fixo (R$)**, que é o **preço que o produto passa a ter** (e não o valor a descontar). Categoria inteira só aceita percentual.
5. Se quiser, informe a **Qtd. Mínima** para ter o preço e a **Qtd. máx. por venda**: é o máximo de unidades **do mesmo produto** que sai com preço promocional **em cada venda** (não é um total da promoção). Se a quantidade passar do máximo, o item inteiro sai pelo preço normal. Na venda e no orçamento, as linhas repetidas do produto contam juntas: a linha que ultrapassaria o máximo sai pelo preço normal. No aplicativo e nas peças da ordem de serviço, o máximo vale para cada item.
6. Em produtos específicos, clique em `+`, digite a referência do produto e tecle `Enter`.
7. Salve (`✓`).

![Cadastro de promoção](img/95-promocao.png)

Na venda, o item mostra a promoção e já vem com o preço dela:

![Promoção aplicada na venda](img/100-venda-preco-promocao.png)

Regras:

- Em produtos específicos, o preço promocional não pode ficar abaixo do **preço de compra** nem acima do preço de venda.
- O mesmo produto (ou categoria) não pode ter **duas promoções ativas no mesmo período**.
- Depois de **enviada ao aplicativo**, só é possível mudar o desconto, as quantidades e o campo **Ativo**, e ela não pode ser excluída. Para mudar o resto, desmarque **Ativo** e crie outra.

A lista da tela mostra a situação de cada uma: **Vigente**, **Agendada**, **Encerrada** ou **Inativa**. Para listar, clique na lupa.

## Ajuste de preço em lote

Muda o preço de vários produtos de uma vez, por percentual. Abra **Cadastros > Preços > Ajuste de preço em lote** e escolha a aba:

| Aba | O que muda |
|---|---|
| **Preço Padrão** | O preço do cadastro do produto |
| **Tabela de Preço Diferenciada** | O preço dos produtos que já estão na tabela escolhida |

1. Escolha os filtros (categoria, descrição etc.; na segunda aba, primeiro a tabela).
2. Clique no botão **Carregar** (raio).
3. Marque os produtos, ou clique em **Marcar Todos**.
4. Informe o **Percentual de Reajuste** e em **Aplicar sobre** escolha **À Vista**, **A Prazo** ou **Ambos**.
5. Clique em **Aplicar** e confira as colunas de preço novo. Até aqui nada foi gravado.
6. Clique em **Confirmar** (`✓`) e responda **Sim**.

![Conferência antes de confirmar](img/96-ajuste-preco-lote.png)

> Depois de confirmado, o ajuste **não pode ser desfeito**. A seta ao lado do raio só volta aos filtros **antes** de confirmar.

O ajuste na aba **Preço Padrão** leva o novo preço também à [tabela padrão](#a-tabela-padrão), quando ela estava igual ao produto. Para reajustar as outras tabelas, repita na segunda aba.

## Histórico de preço

No cadastro do produto, a aba **Histórico de Preço** mostra cada mudança: data, à vista ou a prazo, tabela, preço anterior, preço novo, percentual e quem mudou. Escolha o período e clique em **Filtrar**.

![Histórico de preço](img/97-historico-preco.png)

## Configurações de preço

Em **Administração > Configuração** (pede a senha do administrador), aba **Pedido / Venda Mobile**:

![Opções de preço na configuração](img/98-config-precos.png)

| Opção | O que faz |
|---|---|
| **Tabela de preço padrão** | Recebe os produtos novos. Com o preço por cidade ligado, o aplicativo a usa quando o vendedor não tem tabela |
| **Permite Alterar preço unitário** | Deixa o vendedor digitar outro preço no aplicativo |
| **Permite desconto no pedido aplicativo** | Mostra o desconto no aplicativo |
| **Preço por cidade do cliente** | Liga o [preço por cidade e região](#preço-por-cidade-e-região) |
| **Desconto máximo padrão (%)** | Maior desconto por item. Vazio significa sem limite |
| **Servidor recusa acima do máximo** | O pedido do aplicativo acima do limite não é aceito |

### Desconto máximo

No cadastro do produto, **Desc. máx. (%)** vale no lugar do padrão; `0` não aceita desconto. Preço digitado abaixo do preço do produto (ou da tabela da cidade do cliente) também conta como desconto. No computador, a venda acima do limite só finaliza com [liberação por senha](06-vendas.md#desconto-acima-do-máximo).

Marque **Servidor recusa acima do máximo** somente quando todos os vendedores estiverem com o aplicativo atualizado: o pedido recusado continua pendente no celular até o preço ser corrigido. Desmarcada, o pedido entra e a importação avisa.
