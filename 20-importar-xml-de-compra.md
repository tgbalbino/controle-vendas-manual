# 20. Importar o XML de uma compra

[Voltar ao índice](README.md)

Menu **Operações > Entradas > Importação XML**.

**Neste capítulo:** [para que serve](#para-que-serve) · [passo a passo](#passo-a-passo) · [fornecedor](#fornecedor-da-nota) · [vincular os produtos](#vincular-os-produtos) · [depois de gerar](#depois-de-gerar-a-entrada) · [mensagens](#mensagens-comuns)

## Para que serve

Em vez de digitar uma compra, você escolhe o arquivo **XML da nota fiscal** que o fornecedor enviou. O sistema lê a nota, confere os valores e monta a **entrada de compra** para você revisar.

Importante:

- só vale a **NF-e (modelo 55)**; cupom fiscal (NFC-e), resumo da nota e arquivo de evento não servem;
- a entrada nasce **Pendente**. O estoque e o contas a pagar **só mudam quando você finaliza** a entrada, como numa compra digitada;
- a entrada importada mostra **"- XML"** no campo Status; passe o mouse para ver a chave da nota;
- o sistema **não consulta a SEFAZ**: ele não sabe se a nota continua válida. A tela diz isso em **Situação**.

## Passo a passo

![Importação de XML com a nota lida](img/120-xml-importacao-carregada.png)

1. Clique em **Selecionar XML...** e escolha o arquivo.
2. Confira o emitente, o número, o valor e a situação da nota. Os avisos e erros aparecem na caixa abaixo da lista.
3. Se o fornecedor não estiver cadastrado, resolva em [Fornecedor da nota](#fornecedor-da-nota).
4. Vincule cada item a um produto, em [Vincular os produtos](#vincular-os-produtos).
5. Clique em **Gerar entrada pendente**. A entrada abre na tela de Entrada para você conferir, ajustar o pagamento e finalizar.

O botão **Gerar entrada pendente** só liga quando a nota não tem erro, o fornecedor está cadastrado e todos os itens têm produto.

## Fornecedor da nota

O sistema procura o emitente pelo CNPJ.

| O que aparece | O que fazer |
|---|---|
| **Fornecedor cadastrado** (verde) | Nada. Siga para os produtos. |
| **O emitente da nota não está cadastrado** | Clique em **Cadastrar fornecedor** e confirme. O cadastro usa os dados da nota (nome, endereço, inscrição). Complete o que faltar depois, no cadastro de Pessoas. |
| **Já está cadastrado, mas não como fornecedor** | Clique em **Marcar como fornecedor** e confirme. |

Nada é cadastrado sem a sua confirmação. Se a cidade do emitente não existir no cadastro de cidades, o sistema avisa e você cadastra o fornecedor manualmente.

## Vincular os produtos

![Escolha do produto](img/121-xml-vincular-produto.png)

Cada linha da nota tem o **código do produto no fornecedor**. O sistema procura um produto que já esteja ligado a esse código para aquele fornecedor. Se não achar, usa o código de barras (GTIN) apenas como sugestão, e só quando existe um único produto com ele.

Para os itens **Pendentes de vínculo**: selecione a linha, clique em **Vincular produto...** e escolha o produto. A compra pode ser em uma unidade e a venda e o estoque em outra. O sistema compara a unidade da nota com a **UN - Venda** do produto, que é a do estoque. Se forem diferentes (por exemplo, a nota vem em **CX** e o estoque é em **UN**), o sistema pergunta o **fator**: quantas unidades do estoque tem cada unidade da nota. A coluna **Qtd. entrada** mostra a quantidade já convertida. Use **Alterar fator...** para corrigir.

![Fator de conversão: a nota vem em CX e o estoque é em UN](img/122-xml-fator-conversao.png)

Se o produto **ainda não existe**, selecione a linha e clique em **Cadastrar produto...**. O cadastro abre já em inclusão, com descrição, unidade, código de barras (quando a nota informa), custo e fornecedor vindos do XML. Complete o que faltar (categoria, preço de venda etc.) e salve: o item fica vinculado ao produto novo e o NCM, o CEST e o GTIN da nota vão para a aba Fiscal do produto. Se fechar o cadastro sem salvar, nada muda.

![Cadastro de produto aberto com os dados do item do XML](img/123-xml-cadastrar-produto.png)

![Itens vinculados, com o fator e a quantidade já convertida](img/124-xml-itens-vinculados.png)

Com **Memorizar código, unidade e fator no cadastro do fornecedor** marcado, a ligação fica guardada e a próxima nota desse fornecedor já vem vinculada.

## Depois de gerar a entrada

![Entrada pendente gerada pelo XML](img/125-xml-entrada-pendente.png)

- A entrada abre com fornecedor, número, série, emissão, itens, descontos e frete da nota. O **valor total** deve ser igual ao valor da nota.
- Quando o fornecedor informa o **lote e a validade** do produto na nota (comum em medicamentos e alimentos), a coluna **Validade** do item já vem preenchida. Se a nota traz mais de um lote do mesmo item, vale a **menor** validade. Sem essa informação no XML, o campo fica vazio e você pode digitar a validade ao alterar o item.
- Informe o pagamento (as parcelas do XML são só conferência) e **finalize** quando estiver certo. Só então o estoque aumenta.
- A mesma nota não entra duas vezes: se a chave, ou o fornecedor com o mesmo número e série, já estiver numa compra, o sistema avisa em qual entrada ela foi lançada.

## Mensagens comuns

| Mensagem | Significa |
|---|---|
| O arquivo é apenas um resumo / é um evento | Peça ao fornecedor o XML **completo** da nota (com o protocolo). |
| Somente NF-e modelo 55 pode ser importada | O arquivo é de outro tipo de nota. |
| O destinatário do XML não é a empresa | A nota foi emitida para outro CNPJ. |
| O total da nota não confere com a soma dos componentes | Os valores do XML não fecham; fale com o fornecedor. |
| XML sem protocolo de autorização | A nota não foi verificada. O sistema pergunta antes de gerar a entrada. |
| Nota denegada pela SEFAZ | A nota não pode ser usada. |
| O número da nota excede os 7 dígitos aceitos na entrada | Lance essa compra manualmente. |
| Esta nota já foi lançada na entrada N | Abra a entrada N; não gere outra. |

## Lotes e validade

Produtos com controle de lotes seguem as regras de [Lote e validade](25-lote-e-validade.md). Confira as quantidades e a validade antes de finalizar.
