# 11. Cadastros financeiros

[Voltar ao índice](README.md)

Menu **Financeiro > Cadastros financeiros**. É aqui que ficam as listas usadas no contas a pagar, nas contas recorrentes e nos lançamentos avulsos. Quem define é o dono ou o gerente.

| Aba | Para quê | Exemplo |
|---|---|---|
| **Plano de Contas** | **Categorias** de receita e de despesa | Aluguel, Salários, Venda de produtos |
| **Centros de Custo** | Setor da loja, se quiser separar | Loja, Entrega |
| **Contas Financeiras** | Onde o dinheiro está | Conta Caixa, conta do banco |
| **Configuração das Rotinas** | Ajustes do sistema | Mexa somente com o suporte |

## Plano de contas (categorias)

![Plano de contas](img/70-plano-contas.png)

A lista é organizada em níveis: **Receitas** e **Despesas**, depois grupos e, dentro deles, as categorias. Somente as contas que **permitem lançamento** podem ser escolhidas como categoria.

Linhas com código `LEG-` são categorias antigas. Combine com o suporte quais a loja vai usar, para não ter duas com o mesmo sentido.

### Criar uma categoria

1. Procure antes: talvez ela já exista.
2. Clique em **Novo**.

![Nova categoria](img/71-categoria-nova.png)

3. Escolha a **natureza** (receita ou despesa), informe o **código** e a **descrição**, escolha a **conta pai** (o grupo) e marque **Aceita lançamentos**.
4. Salve.

O botão **Importar cadastro padrao** traz uma estrutura pronta. Use na implantação, com o suporte.

## Contas financeiras

![Contas financeiras](img/72-contas-financeiras.png)

Cadastre uma conta para cada lugar onde o dinheiro entra ou sai. Poucas e claras.

## Preencher lançamentos antigos

Lançamentos feitos antes de a loja configurar os padrões podem estar sem **plano de contas**, **centro de custo** ou **conta financeira**. O botão **Preencher lançamentos antigos** completa esses campos usando os padrões da aba **Configuração das Rotinas**: primeiro o da própria rotina e, se não houver, o padrão geral de entradas ou de saídas.

1. Confira os padrões na aba **Configuração das Rotinas**.
2. Clique em **Preencher lançamentos antigos**.
3. Leia o resumo, que mostra quantos registros serão alterados, e confirme. Se responder **Não**, nada muda.

- Só os campos **vazios** são preenchidos. O que já estava informado não muda. Lançamento sem histórico recebe o texto **Registro antigo**.
- O **saldo das contas financeiras** passa a incluir os lançamentos que receberem a conta. Faça com o dono ou o gerente.
- Alguns registros podem ficar como estão, por não haver padrão configurado ou por estarem incompletos. O resumo informa quantos.

## Regra

Vale a regra dos [outros cadastros](02-regras-dos-cadastros.md): corrigir a escrita pode, **trocar o significado não** (não transforme "Aluguel" em "Energia": os lançamentos antigos mudariam de sentido). O que não será mais usado, desative.
