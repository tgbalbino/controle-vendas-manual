# 21. Como fazer: passo a passo rápido

[Voltar ao índice](README.md)

Receitas curtas para as tarefas mais comuns. Cada uma traz o caminho no menu, os passos principais e o link do capítulo com todos os detalhes e prints.

**Nesta página:** [cadastrar cliente](#como-cadastrar-um-cliente) · [fornecedor](#como-cadastrar-um-fornecedor) · [vendedor](#como-cadastrar-um-vendedor) · [produto](#como-cadastrar-um-produto) · [fazer uma venda](#como-fazer-uma-venda) · [venda a prazo](#como-fazer-uma-venda-a-prazo) · [receber parcela](#como-receber-uma-parcela) · [cancelar venda](#como-cancelar-uma-venda) · [orçamento](#como-fazer-um-orçamento) · [lançar conta a pagar](#como-lançar-uma-conta-a-pagar) · [pagar conta](#como-pagar-uma-conta) · [mudar preço](#como-mudar-o-preço-de-um-produto) · [consultar estoque](#como-consultar-o-preço-e-o-estoque) · [novo usuário](#como-criar-um-usuário) · [trocar senha](#como-trocar-a-minha-senha) · [fechar o dia](#como-fechar-o-dia) · [backup](#como-fazer-um-backup-agora)

> Antes de cadastrar qualquer coisa, leia as [regras dos cadastros](02-regras-dos-cadastros.md): **nunca reaproveite** o cadastro de uma pessoa ou produto para outra.

## Como cadastrar um cliente

Menu **Cadastros > Pessoa > Pessoas** (atalho `F1`).

1. **Pesquise antes** pelo nome ou CPF/CNPJ, para não duplicar.
2. Clique em **Novo**.
3. Informe primeiro o **CNPJ / CPF** (o sistema avisa se já existir); depois nome, telefones e endereço (no **CEP**, `F2` consulta o endereço).
4. Em **Papéis**, marque **É Cliente**.
5. Se quiser, informe **Categoria**, **Dia de pagamento** e **Limite** de crédito.
6. Clique em **Salvar**.

Mais detalhes: [Pessoas](03-pessoas.md#cadastrar).

## Como cadastrar um fornecedor

É o mesmo cadastro do cliente: **Cadastros > Pessoa > Pessoas**, **Novo** e, em **Papéis**, marque **É Fornecedor**. Se a pessoa já existe como cliente, **altere o cadastro dela** e marque também o papel de fornecedor, sem criar outro.

Mais detalhes: [Pessoas](03-pessoas.md#cadastrar).

## Como cadastrar um vendedor

Também em **Cadastros > Pessoa > Pessoas**: **Novo** e, em **Papéis**, marque **É Vendedor**. Vendedor não é o mesmo que usuário: quem vende **e** usa o computador precisa dos dois cadastros ([Usuários](10-usuarios.md)).

Mais detalhes: [Pessoas](03-pessoas.md#cadastrar).

## Como cadastrar um produto

Menu **Cadastros > Produto > Produtos** (atalho `F2`). Se usar categorias, crie antes em **Cadastros > Produto > Categoria**.

1. **Pesquise antes**, para não duplicar.
2. Clique em **Novo**.
3. Informe **Descrição** completa (marca e tamanho), **unidades**, **preço de compra**, **categoria** e **preço à vista / a prazo**.
4. Código de barras: só se o produto tiver um impresso na embalagem. Sem código, deixe em branco.
5. Clique em **Salvar**.

Para outro tamanho ou sabor, use o botão de **copiar** e revise a descrição e o preço. Mais detalhes: [Produtos](04-produtos.md#cadastrar).

## Como fazer uma venda

Menu **Operações > Saídas > Vendas** (atalho `F3`).

1. **Novo** (+): informe **cliente** e **vendedor** (digite parte do nome e tecle `Enter`).
2. No **+** da lista de itens, escolha o produto, a **quantidade** e confira o valor. **Salvar** inclui o item e deixa a janela aberta para o próximo.
3. Clique no **✓** (`F7`) para salvar: a venda fica **Aberta**.
4. Clique no **$** e informe o pagamento (dinheiro, cartão, Pix, cheque). O **Restante** precisa ficar em zero. **Confirmar**.
5. Clique na **bandeira** (`F5`) para **finalizar**: baixa o estoque e registra o pagamento.

Depois de finalizada a venda não se altera, só se cancela. Mais detalhes: [Vendas](06-vendas.md#incluir-uma-venda).

## Como fazer uma venda a prazo

Siga os passos da venda e, nos **acertos ($)**:

1. Preencha o campo **Duplicata** (a seta verde coloca o que falta).
2. Clique no ícone de **lista** ao lado.
3. Escolha o **Parcelamento** e clique em **Processar**.
4. Confira **vencimentos e valores** e clique em **Confirmar**.
5. Salve e finalize.

Na venda a prazo saem também as **promissórias** para assinatura. Mais detalhes: [Venda a prazo](06-vendas.md#venda-a-prazo-duplicata).

## Como receber uma parcela

Menu **Financeiro > Receber > Recebimento de Nota/Duplicata** (atalho `F8`).

1. Informe o **cliente** (ou marque **Só vencidas**) e clique na **lupa**.
2. **Marque** as parcelas que o cliente vai pagar.
3. Clique em **+ Forma**, escolha como ele pagou e o valor (**Preencher com o saldo** completa o que falta).
4. Confira a **data**, os **juros** e o **troco** e clique no **✓ verde** (`F1`).
5. Responda **Sim** para imprimir o recibo.

Se o cliente pagar menos que o total marcado, o resto fica em aberto. Mais detalhes: [Recebimentos](07-recebimentos.md#receber-parcelas).

## Como cancelar uma venda

Menu **Operações > Saídas > Vendas**, na lista (lupa).

1. Localize a venda e clique na **lixeira** da linha.
2. Escolha o **motivo** e confirme.

Só dá para cancelar venda finalizada há **até 5 dias** e **sem parcela recebida** (se houver recebimento, [estorne antes](07-recebimentos.md#estornar-um-recebimento)). Se o cliente pagou à vista, a devolução do dinheiro é feita por você. Mais detalhes: [Cancelar uma venda](06-vendas.md#cancelar-uma-venda).

## Como fazer um orçamento

Orçamento é a proposta de preço antes da venda: não baixa estoque nem gera financeiro. Veja o passo a passo em [Fazer um orçamento](18-orcamentos.md#fazer-um-orçamento) e, quando o cliente aceitar, [Gerar a venda](18-orcamentos.md#gerar-a-venda).

## Como lançar uma conta a pagar

Menu **Financeiro > Contas a Pagar**.

1. Clique em **Novo** (+).
2. Informe **fornecedor**, **categoria** (obrigatória), **conta financeira**, **documento**, **valor total** (somando todas as parcelas), **parcelas** e o **vencimento da 1ª parcela**.
3. **Salvar** e confirmar.

Para aluguel, internet e outras contas de todo mês, use as [contas que se repetem](08-contas-a-pagar.md#contas-que-se-repetem). Mais detalhes: [Lançar uma conta](08-contas-a-pagar.md#lançar-uma-conta).

## Como pagar uma conta

Em **Financeiro > Contas a Pagar**, aba **Em Aberto**:

1. Selecione o título e clique na **bandeira**.
2. Confira a **data**, o **valor pago**, os **juros** e a **forma de pagamento**.
3. Clique em **Confirmar**.

Pagou errado? Aba **Histórico de Baixas**, **Estornar Baixa**. Mais detalhes: [Pagar](08-contas-a-pagar.md#pagar-baixar).

## Como pagar várias contas de uma vez

Em **Financeiro > Contas a Pagar**, clique em **Baixar vários títulos**, marque o que vai pagar, informe a data e a forma de pagamento e confirme. Mais detalhes: [Pagar vários títulos de uma vez](08-contas-a-pagar.md#pagar-vários-títulos-de-uma-vez).

## Como mudar o preço de um produto

Em **Cadastros > Produto > Produtos**, pesquise o produto, clique em **Alterar**, mude o preço e **Salvar**. As vendas já feitas **continuam com o preço antigo** e a aba **Histórico de Preço** guarda a mudança.

Para vários produtos de uma vez (reajuste, promoção, tabela de atacado), veja [Preços](19-tabelas-de-preco.md#ajuste-de-preço-em-lote).

## Como consultar o preço e o estoque

Menu **Operações > Estoque > Consulta Preço / Estoque de produto**: digite o código ou parte do nome. Role a lista para a direita para ver o estoque e o estoque mínimo. Mais detalhes: [Consulta](12-estoque-e-precos.md#consultar-preço-e-estoque).

## Como criar um usuário

Só o administrador. Primeiro crie o **grupo** (o que a pessoa pode usar) e depois o usuário:

1. **Administração > Grupos de Usuário**, **Novo**, marque as permissões e salve.
2. **Administração > Usuários Sistema**, **Novo**: nome, **e-mail**, **login** e **grupo** (sempre escolha um) e salve.
3. Com a pessoa presente, faça o **primeiro acesso**: ela digita o login e cria a própria senha.

Mais detalhes: [Usuários e permissões](10-usuarios.md).

## Como trocar a minha senha

Menu **Cadastros > Meu perfil**: informe a senha atual, a nova duas vezes e clique em **Salvar nova senha**. Esqueceu a senha? O administrador usa **Resetar senha** ([passo a passo](10-usuarios.md#5-esqueceu-a-senha)).

## Como fechar o dia

Siga o [roteiro do fechamento](14-fechamento-do-dia.md#roteiro): conferir vendas em aberto, vendas e recebimentos do dia por forma de pagamento, despesas pagas, o dinheiro da gaveta e o backup.

## Como fazer um backup agora

Só no computador principal: **Administração > Backup**, confira a pasta e clique em **Fazer backup agora**. O backup automático roda todo dia às 12h e às 18h, mas **leve uma cópia para fora** do computador (pendrive, HD externo ou nuvem). Mais detalhes: [Backup](13-empresa-impressao-e-backup.md#backup-cópia-de-segurança).

## Não achou o que procurava?

Use a **Pesquisa** no alto da página ou a lista [Como faço para...](README.md) por assunto. Dúvidas comuns e mensagens do sistema estão em [Perguntas frequentes](22-perguntas-frequentes.md).
