# 3. Pessoas: clientes, fornecedores e vendedores

[Voltar ao índice](README.md)

Menu **Cadastros > Pessoa > Pessoas** (atalho `F1`).

Clientes, fornecedores, vendedores e transportadoras ficam **no mesmo cadastro**. O que diferencia são os **papéis**. A mesma pessoa pode ter mais de um: marque os dois no mesmo cadastro, não crie dois.

![Lista de pessoas](img/10-pessoa-lista.png)

## Cadastrar

1. **Pesquise antes**, para não duplicar.
2. Clique em **Novo**.

![Nova pessoa](img/11-pessoa-nova.png)

3. Comece pelo **CNPJ / CPF**, o primeiro campo: se o documento já for de outra pessoa, o sistema avisa ao sair dele, com o código e o nome. Depois preencha nome, telefones e endereço. No campo **CEP**, a tecla `F2` consulta o endereço. Sem número, use o botão **S/N**.
4. Em **Papéis**, marque ao menos um: **É Cliente**, **É Fornecedor**, **É Vendedor**, **É Transportadora** ou **É Mecânico/Técnico** (quem executa o serviço da Ordem de Serviço sem vender).
5. Os **Dados de Cliente** só ficam habilitados com **É Cliente** marcado. Para cliente, informe se quiser: **Categoria**, **Dia de pagamento** e **Limite** de crédito (passe o mouse sobre os campos para ver uma explicação de cada um).
6. Clique em **Salvar**.

Na lista de pessoas, as colunas **Mecânico** e **Transportador** mostram quem tem cada papel. Ao abrir Pessoas, a tela de escolha da visão tem um cartão **Mecânicos** (atalho **Alt+M**), e o filtro **Mecânico/Técnico** ou **Transportadora** (botão **Filtros**) lista só essas pessoas.

Se faltar algo, o sistema mostra a lista completa:

![Campos obrigatórios](img/12-pessoa-obrigatorios.png)

## Lista de municípios

A lista de cidades se atualiza sozinha: uma vez por dia, ao entrar no sistema, ele confere se há uma lista nova na internet. Só inclui cidades que faltam e corrige nomes; nenhum cadastro perde a cidade.

Para atualizar na hora, abra a pesquisa de cidade no cadastro e clique no botão **Atualizar a lista de municípios pela internet** (setas em círculo). A mensagem informa quantas cidades foram incluídas e corrigidas, ou que a lista já está atualizada.

## Abas úteis

| Aba | Para quê |
|---|---|
| Observações | Anotações sobre a pessoa |
| Localização | Latitude, longitude e mapa do cliente (recebidos do aplicativo) |
| Histórico da Pessoa | Movimentos já feitos |
| Endereços de entrega | Outros endereços do mesmo cliente |
| Transporte (só cliente já salvo) | Transporte padrão das notas de venda: modalidade, transportadora, veículo e espécie/marca dos volumes. O rascunho da NF-e já nasce com esses dados quando a venda não informa frete. Se houver espécie ou marca, vem um volume com quantidade 1 e pesos zerados para ajustar. A transportadora e o veículo precisam estar cadastrados antes |
| Comissões (só vendedor, para quem tem acesso ao financeiro) | Consulta das comissões processadas do vendedor |

## Configurar a comissão do vendedor

Na pessoa que é **vendedor**, abra a aba **Vendedor** e escolha o **Tipo de comissão**:

![Aba Vendedor: tipo de comissão e percentual](img/48-pessoa-vendedor-comissao.png)

| Tipo de comissão | Como calcula |
|---|---|
| Não gera comissão | O vendedor não entra no fechamento |
| Usa percentual geral | O mesmo percentual, informado em **Percentual geral/fallback**, para todos os produtos |
| Usa comissão por produto | Só os produtos com percentual próprio para esse vendedor |
| Produto; na ausência, percentual geral | O percentual do produto; sem ele, o **Percentual geral/fallback** |

Nas duas opções por produto, clique em **Percentual por produto...** (ao lado do percentual geral). Vendedor novo precisa ser gravado antes; depois, abra o cadastro de novo. Na tela, **Carregar produtos** lista todos os produtos com 0%; informe o percentual de cada um e confirme. Os percentuais são gravados ao confirmar, mesmo que o cadastro do vendedor ainda não tenha sido salvo.

Clique em **Salvar**. Para calcular e pagar, veja [Comissão de vendedor](08-contas-a-pagar.md#comissão-de-vendedor).

## Comissões do vendedor

Na pessoa que é **vendedor** (e já está gravada), a aba **Comissões** mostra, no período escolhido, cada fechamento de comissão: período, data em que foi gerado, valor das vendas e da comissão, título a pagar, vencimento, situação do título, valor pago e data do pagamento. Dê dois cliques em uma linha para ver as vendas e produtos daquele fechamento.

![Aba Comissões do vendedor](img/47-pessoa-comissoes.png)

Acima da grade ficam três totais: **comissão fechada no período**, **pago no período** (pela data do pagamento) e **a pagar** (saldo dos títulos abertos). No rodapé da grade ficam os totais das colunas. Fechamentos desfeitos não aparecem aqui nem entram nos totais. A aba é só de consulta; a comissão é processada em **Relatórios > Comissões**.

## Alterar, excluir, desativar

Leia as [regras dos cadastros](02-regras-dos-cadastros.md). Em resumo: **atualize** os dados da mesma pessoa, **nunca troque por outra**, **desative** quem não usa mais.

O sistema também não deixa desmarcar um papel que já tem movimento (por exemplo, tirar **É Cliente** de quem já comprou).

## Importar clientes cadastrados no aplicativo

Na tela **Importação Mobile**, clique em **Processar Pedidos**. Esse botão também busca os clientes cadastrados no aplicativo, mesmo quando ainda não há pedidos. Confira a quantidade de clientes novos na aba **Resumo** e os detalhes na aba **Log**.

A ausência de vendedor habilitado ou de reprocessamentos para consultar pedidos é registrada no log e não impede a busca dos clientes. Não é necessário lançar um pedido para importar cadastros.

Se aparecer o aviso de que não há vendedores ativos com acesso ao aplicativo, abra **Pessoas**, selecione o vendedor e confira **Vendedor ativo** e **Acesso ao aplicativo mobile** na aba **Vendedor**. A busca de clientes continua normalmente.
