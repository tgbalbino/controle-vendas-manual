# 22. Perguntas frequentes

[Voltar ao índice](README.md)

As dúvidas mais comuns, por assunto. Se a sua não estiver aqui, use a **Pesquisa** no alto da página, veja os [passos rápidos](21-como-fazer.md) ou fale com o suporte (veja [como pedir ajuda](09-rotina-e-duvidas.md#ao-pedir-ajuda-ao-suporte)).

**Assuntos:** [cadastros](#cadastros) · [produtos e preços](#produtos-e-preços) · [vendas](#vendas) · [recebimentos e contas a pagar](#recebimentos-e-contas-a-pagar) · [usuários e acesso](#usuários-e-acesso) · [impressão e backup](#impressão-e-backup)

## Cadastros

**Não consigo excluir um cliente, fornecedor ou produto.**
Ele já tem história (venda, parcela ou conta) e o sistema protege o histórico. [Desative](02-regras-dos-cadastros.md#regra-4-deixou-de-usar-desative) em vez de excluir. Excluir só vale para cadastro feito por engano, nunca usado.

**O cliente parou de comprar (ou faleceu). Posso usar o cadastro dele para outro cliente?**
**Não, nunca.** As compras e as dívidas antigas passariam para o nome do novo. Desative o antigo e crie um cadastro novo ([regra 1](02-regras-dos-cadastros.md#regra-1-nunca-reaproveite-um-cadastro)).

**O mesmo cliente também é fornecedor. Preciso de dois cadastros?**
Não. Na mesma pessoa, marque os dois papéis em **Papéis** ([Pessoas](03-pessoas.md#cadastrar)).

**Posso corrigir o nome ou o telefone de um cliente?**
Sim: corrigir erro de digitação e atualizar telefone, e-mail e endereço é alterar a **mesma pessoa** ([regra 2](02-regras-dos-cadastros.md#regra-2-o-que-pode-ser-alterado-à-vontade)).

**O sistema não deixa desmarcar "É Cliente".**
A pessoa já comprou. Papel que já tem movimento não pode ser retirado.

**Como impedir vendas para um cliente que não paga?**
Marque a situação **Bloqueado** no cadastro: a venda passa a pedir motivo e senha de liberação ([Cliente bloqueado](06-vendas.md#cliente-bloqueado)).

**Escolhi um cliente (ou produto) e o sistema diz que está inativo.**
Cliente e produto desativados não entram na venda. Reative o cadastro (marque **Ativo**) ou escolha outro.

## Produtos e preços

**Mudei o preço e as vendas antigas continuaram com o valor velho. É erro?**
Não. A venda guarda o preço do dia em que foi feita. A aba **Histórico de Preço** do produto mostra as mudanças ([Preços](04-produtos.md#preços)).

**Como dar um preço diferente para atacado, ou promoção?**
Use as [tabelas de preço](19-tabelas-de-preco.md#tabelas-de-preço) e o [preço promocional](19-tabelas-de-preco.md#preço-promocional).

**Qual preço a venda usa?**
Veja [Qual preço vale](19-tabelas-de-preco.md#qual-preço-vale).

**O produto saiu de linha. Posso trocar o cadastro por outro produto?**
Não. Desmarque **Ativo** e cadastre o produto novo.

**O estoque está errado.**
Consulte o histórico do produto (`F1` na [Consulta de preço e estoque](12-estoque-e-precos.md#consultar-preço-e-estoque)) e veja [Estoque inicial e acertos](12-estoque-e-precos.md#estoque-inicial-e-acertos). O administrador também tem o [rastro do produto](12-estoque-e-precos.md#por-que-o-saldo-de-um-produto-está-assim-administrador).

**A nota fiscal foi recusada por causa do código de barras.**
Produto sem código de barras próprio deve ficar com o campo **em branco**. Um código interno ali faz a nota ser recusada ([Produtos](04-produtos.md#cadastrar)).

## Vendas

**A lista de vendas está vazia.**
A lista abre pedindo um filtro. Use a lupa e informe um critério (número, cliente ou data) ou **Últimos 30 dias** ([Consultar vendas](06-vendas.md#consultar-vendas)).

**A venda não deixa finalizar.**
Leia a mensagem. Quase sempre o pagamento não fecha com o total (o **Restante** dos acertos precisa estar em zero) ou há um campo obrigatório vazio, marcado com `*` vermelho. Veja as [mensagens comuns](06-vendas.md#mensagens-comuns).

**Finalizei a venda errada. E agora?**
Se foi há até 5 dias e nenhuma parcela foi recebida, [cancele](06-vendas.md#cancelar-uma-venda) e refaça (o botão **copiar** ajuda). Depois de 5 dias só por devolução, com o suporte.

**Por que não posso alterar uma venda finalizada?**
Ela já baixou o estoque e gerou o financeiro. A correção é cancelar e refazer ([Alterar ou corrigir](06-vendas.md#alterar-ou-corrigir-uma-venda)). Venda **Aberta** (salva, mas não finalizada) pode ser alterada.

**Cancelei a venda e o cliente tinha pago em dinheiro. O sistema devolve?**
O sistema só registra o estorno. A devolução do dinheiro é feita por você.

**O sistema não deixa cancelar a venda.**
Há três causas: parcela já recebida (faça o [estorno do recebimento](07-recebimentos.md#estornar-um-recebimento) antes), venda finalizada há mais de 5 dias ou venda com NF-e emitida. Veja [Quando o sistema não deixa cancelar](06-vendas.md#quando-o-sistema-não-deixa-cancelar).

**Pede senha de liberação ao dar desconto.**
A loja definiu um desconto máximo e o item passou dele. Quem tem a senha libera, com motivo, ou corrija o preço ([Desconto acima do máximo](06-vendas.md#desconto-acima-do-máximo)).

**Apareceu "Já há um lançamento aberto".**
Há outra aba com uma venda aberta. Feche essa aba e tente de novo.

**A aba da venda ficou em branco depois de imprimir.**
A venda foi gravada normalmente. Feche a aba no **✕** e abra a venda de novo pela lista. **Não faça a venda outra vez.**

**O cliente quer o mesmo pedido da última vez.**
Na lista de vendas, selecione a venda e use **copiar** ([Copiar uma venda](06-vendas.md#copiar-uma-venda)).

**Quero passar o preço antes de vender.**
Faça um [orçamento](18-orcamentos.md) e depois [gere a venda](18-orcamentos.md#gerar-a-venda).

## Recebimentos e contas a pagar

**Recebi a parcela errada (valor ou cliente).**
Faça o [estorno do recebimento](07-recebimentos.md#estornar-um-recebimento) em **Financeiro > Receber > Estorno de Recebimento** e receba de novo.

**O cliente pagou só uma parte da parcela.**
Marque a parcela e informe o valor pago: o sistema quita o que der e deixa o resto em aberto (parcial) ([Receber parcelas](07-recebimentos.md#receber-parcelas)).

**Como imprimir de novo o recibo?**
**Financeiro > Receber > Consulta de recebimentos**, selecione e clique na impressora ([Segunda via](07-recebimentos.md#segunda-via-do-recibo)).

**Como saber quem está devendo?**
**Financeiro > Receber > Consulta de receber** ([Consulta](07-recebimentos.md#consultar-o-que-há-para-receber)), ou o relatório **Em aberto p/ Cliente** ([Fechamento do dia](14-fechamento-do-dia.md#relatórios-de-contas-a-receber)).

**Paguei uma conta errada.**
Em **Contas a Pagar**, aba **Histórico de Baixas**, **Estornar Baixa**. O título volta a ficar em aberto ([Estornar pagamentos](08-contas-a-pagar.md#ver-e-estornar-pagamentos)).

**Não consigo excluir uma conta a pagar.**
Título já pago precisa ter a baixa estornada antes. Excluir pede um motivo e o título fica como cancelado ([Alterar ou excluir](08-contas-a-pagar.md#alterar-ou-excluir-um-título)).

**A conta se repete todo mês (aluguel, internet).**
Cadastre como [conta recorrente](08-contas-a-pagar.md#contas-que-se-repetem), em vez de lançar mês a mês.

## Usuários e acesso

**O sistema abriu em "somente consulta".**
A licença não pôde ser validada. Confira a internet, feche e abra o sistema; se continuar, chame o suporte.

**Esqueci a senha.**
Peça ao administrador para usar **Resetar senha** ([Esqueceu a senha](10-usuarios.md#5-esqueceu-a-senha)). Ele gera um código temporário, válido por 1 hora.

**Um funcionário saiu da loja.**
Desmarque **Usuário Ativo**: ele não entra mais e o que fez continua registrado ([Quando alguém sai](10-usuarios.md#6-quando-alguém-sai-da-loja)). Não reaproveite o usuário para o substituto.

**Um usuário vê menus demais (ou de menos).**
O que ele pode usar vem do **grupo**. Confira o grupo do usuário ([Grupos](10-usuarios.md#1-grupos-o-que-cada-um-pode-usar)). Usuário sem grupo vê tudo.

**A tela ficou bloqueada sozinha.**
É o bloqueio por inatividade: digite a senha para continuar ([Bloquear a tela](01-primeiros-passos.md#bloquear-a-tela-e-trocar-de-usuário)). Para sair do usuário, use o logout.

**Quero deixar um vendedor lançar só as próprias vendas.**
Use o [perfil de vendedor de balcão](10-usuarios.md#7-vendedor-de-balcão-perfil-restrito).

## Impressão e backup

**A impressão não sai.**
A impressora precisa estar instalada e funcionando no Windows do computador que imprime. Veja [Impressão](13-empresa-impressao-e-backup.md#impressão) e como [reimprimir](06-vendas.md#reimprimir).

**Cada quanto o backup é feito? Preciso fazer algo?**
O computador principal faz sozinho às 12h e às 18h. Confira em **Administração > Backup** ao menos uma vez por semana e leve uma cópia para fora do computador ([Backup](13-empresa-impressao-e-backup.md#backup-cópia-de-segurança)).

**Quero recuperar um backup.**
Chame o suporte. Não tente por conta própria.

## Ao pedir ajuda ao suporte

Informe o que estava fazendo, a **mensagem exata** (pode ser uma foto da tela), o número da venda ou do documento e o horário. **Nunca envie sua senha.** Mais em [Ao pedir ajuda ao suporte](09-rotina-e-duvidas.md#ao-pedir-ajuda-ao-suporte).
