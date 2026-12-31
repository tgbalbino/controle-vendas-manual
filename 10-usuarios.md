# 10. Usuários e permissões

[Voltar ao índice](README.md)

**Usuário** é quem entra no sistema, com login e senha. Não confunda com **vendedor**, que é um [cadastro de pessoa](03-pessoas.md) escolhido na venda. Quem vende e também usa o computador precisa dos dois.

Cadastre **um usuário para cada pessoa**. Senha compartilhada impede saber quem fez cada coisa.

## Onde fica

Menu **Administração**. As telas de usuários, de grupos e de **Chaves PIX** são somente do **administrador**.

![Menu Administração](img/50-menu-administracao.png)

## 1. Grupos: o que cada um pode usar

O **grupo** reúne as permissões. Crie os grupos antes dos usuários, por exemplo "Vendedor" e "Financeiro".

![Grupos de usuário](img/54-grupo-lista.png)

Em **Administração > Grupos de Usuário**, clique em **Novo** (+), escreva a descrição, marque o que o grupo pode usar e clique no **✓**. No campo **Desconto máximo no PDV (%)** dá para limitar o desconto que o grupo concede na [frente de caixa](06-vendas.md#frente-de-caixa-pdv); vazio = sem limite.

![Cadastro do grupo](img/55-grupo-cadastro.png)

| Opção | Libera |
|---|---|
| Administrador | Tudo |
| Acesso ao menu Financeiro | Menu **Financeiro**: receber, pagar |
| Acesso ao menu Cadastro | Menu **Cadastros** |
| Acesso ao menu Lançamentos | Menu **Operações**: vendas e demais movimentos |
| Acesso ao menu Relatórios | Menu **Relatórios e análises** |
| Acesso ao Dashboard de Faturamento/Estoque | Indicadores de vendas e estoque na tela inicial |
| Consultar liberações de cliente bloqueado | Consulta de quem liberou cliente bloqueado |

As opções fiscais são independentes: consultar e imprimir não autoriza emitir ou manifestar. **Manifestar NF-e recebida** permite registrar solicitações de manifestação, e **Retificar manifestação de NF-e** permite retificar uma conclusão dentro das condições admitidas. Veja [notas recebidas e manifestação](17-notas-recebidas-e-manifestacao.md). Administrador mantém acesso completo.

Os quadradinhos **Grupo Ativo** e **Administrador** podem aparecer com um traço (–) ao alterar. Confira o valor real nas colunas **Ativa** e **Administrador** da lista.

> ⚠️ **Não desative nem exclua um grupo que ainda tem usuários.** As restrições dele deixam de valer. Primeiro troque essas pessoas de grupo.

## 2. Cadastrar um usuário

Em **Administração > Usuários Sistema**, clique em **Novo** (+).

![Usuários do sistema](img/51-usuario-lista.png)

![Novo usuário](img/52-usuario-novo.png)

| Campo | O que informar |
|---|---|
| Nome e Sobrenome | Nome da pessoa |
| Email | Obrigatório. Use o e-mail da própria pessoa |
| Login | O que ela digita para entrar. **Não pode ser mudado depois** |
| Grupo | **Sempre escolha um.** Sem grupo, o usuário vê todos os menus |

Para o dono ou gerente, escolha o grupo **Administrador**.

Clique no **✓**. O sistema abre a janela de nova senha:

![Janela de senha](img/53-usuario-senha.png)

Você pode escolher:

- **Definir a senha agora:** digite e confirme. A pessoa já entra com essa senha.
- **Deixar a pessoa criar:** clique em **Cancelar**. Ela define a senha no primeiro acesso (passo 3).

## 3. Primeiro acesso

Vale quando você clicou em **Cancelar** na janela de senha.

1. A pessoa digita o **login** e clica em entrar.
2. O sistema pede para **criar a senha** (até 9 caracteres) e confirmar.
3. Depois, ela entra com o login e a senha criada.

> Faça o primeiro acesso **logo depois do cadastro**, com a pessoa presente. Até lá, o usuário está sem senha.

## 4. Trocar a própria senha ou e-mail

Menu **Cadastros > Meu perfil** (para quem tem acesso ao menu Cadastros).

![Meu perfil](img/56-meu-perfil.png)

Informe a senha atual, a nova duas vezes e clique em **Salvar nova senha**.

Para conferir o que digitou, clique no **olho** ao lado de **Senha atual** ou de **Nova senha**; clique de novo para voltar a esconder (a senha também volta a ficar oculta sozinha depois de alguns segundos). O campo **Confirmar nova senha** não tem olho.

## 5. Esqueceu a senha

O administrador seleciona o usuário na lista e clica no botão com o desenho de uma **chave** (dica **Resetar senha**), na barra de cima. O sistema gera um **código temporário**, válido por **1 hora**, mostrado na tela ou enviado ao e-mail já confirmado. A pessoa entra com o código e cria a nova senha.

![Código temporário](img/57-reset-senha.png)

## 6. Quando alguém sai da loja

Abra o usuário e **desmarque Usuário Ativo**. Ele não consegue mais entrar e o que fez continua registrado.

- ❌ **Não troque o nome** para o do substituto: o histórico passaria a apontar para a pessoa errada.
- ❌ **Não exclua** quem já usou o sistema.
- ✅ Crie um usuário novo para o substituto.

Não altere nem desative o usuário **SUPORTE**.

## 7. Vendedor de balcão (perfil restrito)

Para a loja em que **cada vendedor lança a própria venda no balcão**, crie um grupo de perfil restrito. O vendedor entra com o seu login e só vê o necessário. Não precisa digitar o código dele em cada venda.

**Como configurar**

1. Em **Administração > Grupos de Usuário**, use o grupo **Vendedor (balcão)** que já vem pronto ou crie outro. Marque **Perfil restrito (vendedor de balcão)** e, na lista que aparece, marque o que o grupo pode usar (consulta de preço e estoque, venda, venda rápida e orçamento já vêm marcados). Itens marcados como "ainda sem tela liberada" não têm efeito por enquanto.
2. Em **Administração > Usuários Sistema**, crie o usuário, escolha esse grupo e, no campo **Vendedor**, escolha a pessoa vendedora dele. Cada vendedor só pode estar ligado a **um** usuário.
3. Perfil restrito não combina com administrador: o sistema não deixa salvar.

**O que o vendedor vê e faz**

- Só os menus liberados: consultar preço e estoque (sem custo), vender, orçar e ver as **próprias** vendas.
- Na venda e no orçamento o campo **Vendedor** já vem preenchido e não muda. Só se lança venda (não compra, ajuste ou transferência).
- Não cancela venda, não vê custo, não exporta listas para Excel, não vê os avisos da empresa nem os cartões do painel.
- Desconto acima do máximo continua pedindo a liberação de quem tem a senha.
- Se o usuário não tiver vendedor ligado (ou o vendedor estiver inativo), ele entra e consulta, mas **não consegue gravar venda**: o sistema explica o motivo.

> ⚠️ Grupo restrito inativo = usuário sem nenhum acesso. Quem recebe o pagamento continua sendo o caixa ou a retaguarda; o vendedor só lança a venda.
