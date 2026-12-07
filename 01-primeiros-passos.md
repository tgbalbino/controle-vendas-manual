# 1. Primeiros passos

[Voltar ao índice](README.md)

## O caminho do sistema

O trabalho segue sempre a mesma ordem:

**Cadastros → Lançamentos → Financeiro → Baixas → Relatórios**

| Etapa | O que é | Onde ver |
|---|---|---|
| **1. Cadastros** | Clientes, fornecedores, vendedores, produtos e parcelamentos. Faz-se antes e atualiza-se quando muda | [Pessoas](03-pessoas.md) e [produtos](04-produtos.md) |
| **2. Lançamentos** | O que acontece no dia: a **venda** e a **conta a pagar**. A venda finalizada baixa o estoque | [Vendas](06-vendas.md) e [contas a pagar](08-contas-a-pagar.md) |
| **3. Financeiro** | A venda a prazo cria as **parcelas a receber**; a conta lançada fica **a pagar**. O que foi pago na hora já fica registrado | [Consulta de receber](07-recebimentos.md#consultar-o-que-há-para-receber) |
| **4. Baixas** | O cliente paga a parcela, ou a loja paga a conta: dá-se a **baixa** | [Receber](07-recebimentos.md#receber-parcelas) e [pagar](08-contas-a-pagar.md#pagar-baixar) |
| **5. Relatórios** | Conferir o que vendeu, o que entrou, o que saiu e o que falta | [Fechamento do dia](14-fechamento-do-dia.md) |

## Entrar no sistema

![Tela de login](img/01-login.png)

1. Informe o seu **usuário** e a sua **senha**.
2. Clique em **Entrar**.

Cada pessoa deve usar **o próprio usuário**. É por ele que o sistema registra quem fez cada venda, recebimento ou cancelamento. Não empreste a senha.

## Tela principal

![Tela principal](img/02-tela-principal.png)

- **Menu no topo:** Cadastros, Operações, Financeiro, Relatórios e análises, Administração e Ajuda.
- **Ajuda > Manual do usuário:** abre este manual no navegador (precisa de internet).
- **Pesquisar menus** (ou `Ctrl+Shift+K`): digite o nome da tela para abri-la.
- **Visão geral:** o que está vencido e o que vence hoje e na semana, a receber e a pagar.
- **Abas:** cada tela aberta vira uma aba. Feche no **x** da aba.
- **Sino** (à esquerda): avisos do sistema.

## Atalhos mais usados

| Tecla | Abre |
|---|---|
| `F1` | Pessoas |
| `F2` | Produtos |
| `F3` | Vendas |
| `F8` | Recebimento de Nota/Duplicata |

Dentro de algumas telas essas teclas têm outra função, indicada na própria tela.

A tecla `Esc` não descarta o que você está digitando sem antes perguntar.

## Botões das telas de cadastro

![Botões padrão](img/04-botoes-cadastro.png)

| # | Botão | Para quê |
|---|---|---|
| 1 | **Novo** | Cadastrar um registro novo |
| 2 | **Alterar** | Editar o registro selecionado |
| 3 | **Excluir** | Apagar (leia antes as [regras dos cadastros](02-regras-dos-cadastros.md)) |
| 4 | **Salvar** | Gravar o que foi digitado |
| 5 | **Cancelar** | Desistir da alteração |
| 6 | **Selecionar** | Levar o registro escolhido para a tela que chamou o cadastro |
| 7 | **Sair** | Fechar a tela |

Um botão cinza não pode ser usado naquele momento.

## Pesquisar

Nas listas, escolha o campo (por exemplo, **Nome**), digite parte do texto e clique na **lupa**. O botão **Filtros** permite combinar vários critérios.

## Campos obrigatórios

Os campos com **asterisco vermelho** (`*`) precisam ser preenchidos. Ao salvar, o sistema lista tudo o que falta e marca os campos em vermelho.
