# 6. Vendas (sem nota fiscal)

[Voltar ao índice](README.md)

Menu **Operações > Saídas > Vendas** (atalho `F3`). Para passar o preço ao cliente antes de vender, use o [orçamento](18-orcamentos.md).

**Neste capítulo:** [a tela](#a-tela-de-venda) · [cliente e vendedor](#passo-1-cliente-e-vendedor) · [produtos e descontos](#passo-2-produtos-e-descontos) · [salvar](#passo-3-salvar) · [acertos](#passo-4-acertos-pagamento) · [finalizar](#passo-5-finalizar) · [impressão](#impressão) · [consultar](#consultar-vendas) · [corrigir](#alterar-ou-corrigir-uma-venda) · [cancelar](#cancelar-uma-venda) · [mensagens](#mensagens-comuns)

## Situações da venda

| Situação | Significado | Pode alterar? |
|---|---|---|
| **Digitação** | Está sendo preenchida e ainda não foi salva | Sim |
| **Aberta** | Salva, mas não finalizada: **não** baixou estoque nem gerou financeiro | Sim |
| **Faturada** | Finalizada: baixou o estoque e gerou o financeiro | **Não** |
| **Cancelada** | Desfeita, mas continua registrada | **Não** |

## A tela de venda

![Nova venda](img/21-venda-nova.png)

| Botão | Para quê | Atalho |
|---|---|---|
| **+** | Nova venda | `F3` |
| **Lápis** | Alterar uma venda aberta | |
| **✓** | Salvar sem finalizar | `F7` |
| **✗** | Desistir do que está sendo digitado | `F4` |
| **Bandeira** | Finalizar a venda | `F5` |
| **Porta** | Sair da tela | |
| **Impressora** | Imprimir a venda | |
| **$** | Acertos e pagamentos | |

A venda aberta pela lista **Vendas** não tem lupa nem `F6`: para abrir outra venda, volte à lista e escolha a desejada.

Outros atalhos da venda: `F1` cliente, `F2` vendedor, `F9` alterar a observação e `Shift+F1` ver os **vencimentos do cliente** (o que ele ainda deve). O rodapé da tela mostra os atalhos disponíveis no momento.

## Incluir uma venda

A inclusão é feita em cinco passos: cliente e vendedor, produtos, salvar, pagamento e finalizar.

### Passo 1: cliente e vendedor

Clique em **Novo** (+). Informe o **cliente** e o **vendedor**: digite parte do nome e tecle `Enter`, ou use o botão `...`. Se aparecer uma lista, escolha a linha e clique em **OK**.

Confira os nomes. Os campos com `*` vermelho são obrigatórios. A **data da venda** já vem preenchida.

#### Cliente bloqueado

Ao escolher um cliente bloqueado, o sistema pede autorização:

![Cliente bloqueado](img/29-cliente-bloqueado.png)

Escolha o **motivo**, escreva a observação se pedida e use `F1` para informar a senha de liberação. A liberação fica registrada. `Esc` cancela.

### Passo 2: produtos e descontos

Clique no **+** ao lado da lista de itens.

![Incluir produto](img/22-venda-item.png)

1. Digite parte do nome (ou o código) e tecle `Enter`, ou passe o leitor de **código de barras**; se mais de um produto tiver o mesmo código de barras, escolha na lista. Também dá para ler, no campo do produto, o **QR Code** do [catálogo impresso](04-produtos.md) com um leitor que leia QR Code: o cursor vai direto para a quantidade. Vale também no orçamento, nas peças da ordem de serviço e na compra.
2. Informe a **quantidade** e confira o **valor unitário**.
3. Se houver desconto **neste produto**, informe o percentual ou o valor. O percentual pode aparecer com pequena diferença por causa do arredondamento de centavos.
4. Clique em **Salvar**. A janela continua aberta para o próximo produto; para fechar, clique em **Cancelar** (os itens já salvos ficam).

Ao lado da lista de itens ficam os botões **incluir**, **alterar**, **excluir**, **ver** o item e **sugestões** de produtos para o cliente. Ao alterar um item mudam a quantidade, o valor e o desconto, mas **não o produto**: para trocar, exclua o item e inclua o certo.

#### Desconto no total e observação

![Venda com desconto no total e observação](img/23-venda-itens.png)

- **Vlr. Desconto:** desconto sobre a venda inteira. O sistema divide o valor entre os itens (coluna **Desc. do total**).
- **Total descontos** e **Valor Venda:** confira antes de seguir.
- **Observação:** recado que sai na impressão, por exemplo "Entregar no sábado".

### Passo 3: salvar

Clique no **✓**. A venda fica **Aberta** e ganha um número.

![Venda aberta](img/26-venda-aberta.png)

Uma venda aberta pode ficar guardada para depois. Enquanto não for finalizada, o estoque não baixa e nada vai para o financeiro.

### Passo 4: acertos (pagamento)

Com a venda salva, clique no **lápis** (Alterar) e depois no botão **$**. (Em uma venda nova, o **$** já pode ser usado antes de salvar.)

![Acertos com várias formas](img/24-venda-acerto.png)

**Resumo do acerto**

| Quadro | Significado |
|---|---|
| **A pagar** | Valor da venda |
| **Informado** | Soma do que foi digitado |
| **Restante** | O que falta. Precisa ficar em zero (verde) |
| **Troco** | Quanto devolver ao cliente |

**Formas de pagamento** (podem ser combinadas)

| Forma | Como usar |
|---|---|
| **Dinheiro** | Digite o valor **recebido**. Se for maior que o total, o troco aparece |
| **Cartão** | Digite o valor passado na maquininha |
| **Cheque** | Digite o valor. Depois de finalizar, cadastre o cheque em **cheques a receber** |
| **Pix** | Digite o valor. O botão de **QR Code** só funciona com a venda já salva |
| **Duplicata** | Venda a prazo: veja abaixo |

Ao confirmar um acerto com **Cartão**, escolha débito ou crédito e, se houver, a maquininha. Para emitir NF-e, informe o tipo de integração e os dados da transação solicitados. No pagamento integrado, preencha o CNPJ da instituição e a autorização. Sem o tipo de integração, o sistema avisa que a NF-e não poderá ser gerada após a finalização da venda.

![Dados do pagamento com cartão](img/24b-venda-cartao-fiscal.png)

No acerto da venda, selecione **Frete e seguro** para informar quem contratou o transporte e como cada valor será tratado. Use **Cobrado pelo vendedor** para acrescentar o valor ao acerto e ao total da venda. Use **Incluído no preço** quando o custo já estiver nos produtos. Use **Pago a terceiro** quando o pagamento for feito diretamente ao prestador.

Em uma venda **CIF**, o remetente contrata ou assume o transporte. Se cobrar frete ou seguro à parte, esses valores aparecem no total a pagar e são distribuídos entre os itens da NF-e. Em uma venda **FOB**, o destinatário contrata o transporte. Se o valor pago à transportadora for conhecido, informe-o como **Pago a terceiro**. A NF-e informa o frete, e o acerto registra apenas o que o cliente paga ao vendedor. Se o valor for desconhecido, selecione FOB e deixe o valor do frete em zero.

Na lista de **Notas fiscais**, a coluna **Valor (R$)** e os cartões mostram o total da NF-e. Quando há XML autorizado, o e-mail usa esse mesmo valor. Em uma venda FOB, o total fiscal pode incluir o frete pago à transportadora, mesmo que esse valor não faça parte do acerto com o vendedor.

![Total fiscal na grade e nos cartoes de Notas fiscais](img/24e-nfe-total-fiscal.png)

Para emitir NF-e por uma empresa **MEI (CRT 4)**, configure o CSOSN e o CFOP aplicáveis em **Cadastros > Impostos e regras fiscais**. Se aparecer um aviso de incompatibilidade, confira o código com a contabilidade. Corrija a regra e recalcule o rascunho da nota antes de tentar o envio novamente. Na aba **Regras por UF / CFOP**, os botões de edição, nova regra e simulação ficam abaixo do filtro de perfis.

![Botões abaixo do filtro de perfis na aba de regras fiscais](img/cve01020-regras-fiscais.png)

**Virada do ano:** o rascunho de uma venda calculado em um ano anterior não é enviado, porque os impostos podem ter mudado. Use **Recalcular impostos** no rascunho (ou **Refazer rascunhos** no envio em lote) e envie de novo. A devolução não muda: ela repete os impostos da nota original.

![Exemplo recusado para MEI com CSOSN 103 informado](img/24f-regra-nfe-mei.png)

Ao gerar a NF-e de devolução de venda, o sistema recupera os encargos cobrados da nota original autorizada e usa a proporção dos itens devolvidos. O acerto da devolução segue as regras de abatimento e crédito da operação.

**Devolução de compra (saída ao fornecedor):** menu **Operações > Saídas > Devoluções de compras** abre a lista das devoluções, com **Incluir**, **Alterar/Visualizar**, **Imprimir** e **Filtros**, como na lista de vendas. A devolução aberta pela lista não tem a lupa nem o `F6`: a origem (as compras devolvidas) é escolhida na própria devolução. O botão de cancelar vale para devolução aberta e também para finalizada: na finalizada, o aviso de confirmação explica o que será desfeito (os títulos a pagar da compra voltam ao saldo, o crédito com o fornecedor é estornado, a quantidade volta a ficar disponível na compra e a mercadoria volta ao estoque). O cancelamento é recusado se o crédito gerado já foi usado, se houver parcela já recebida ou se a devolução foi finalizada há mais de 5 dias. Quando uma compra tem mais de 5 dias e não pode mais ser estornada, o aviso do estorno oferece abrir a devolução. Se a devolução teve **dinheiro devolvido pelo fornecedor** (acerto), o cancelamento também lança no caixa o estorno desse valor. Se ela já tem **NF-e autorizada**, o sistema explica: dentro do prazo (NF-e: 24 horas; NFC-e: 30 minutos) é preciso cancelar a nota primeiro; passado o prazo, a devolução não pode mais ser cancelada e o caso vai para o contador regularizar.

Para emitir uma NF-e de **devolução ao fornecedor**, informe a chave de cada compra na janela **NF-e do fornecedor**. Se o XML autorizado estiver guardado na compra ou vinculado a ela em Notas recebidas, o sistema usa esse arquivo automaticamente. Se tiver o XML em outro local, cole o caminho completo do arquivo no campo opcional. Para relacionar os itens, confira no cadastro o código do produto usado pelo fornecedor e a unidade e quantidade registradas na compra. O rascunho considera a parte do frete e do seguro cobrada pelo fornecedor, proporcional à quantidade devolvida.

![Chave e XML da compra de origem](img/24d-devolucao-compra-xml.png)

![Frete e seguro da venda](img/24c-venda-frete-seguro.png)



![Pagamento em dinheiro com troco](img/24a-venda-troco.png)

- A **seta verde** ao lado de cada campo (ou `F1` com o cursor nele) preenche com o que falta.
- A **lixeira** apaga a linha selecionada; **Limpar** (`F2`) apaga tudo.
- Troco só existe para dinheiro.
- **Sem moeda de 1 centavo:** o valor em dinheiro é arredondado **para baixo** pela menor moeda do caixa (**Administração > Configuração do sistema**, aba **Administrador**, campo *Menor moeda do caixa*; 0,05 por padrão, 0 desliga). Com 0,05, uma venda de 10,52 em dinheiro cobra 10,50: quem entrega 11,00 recebe 0,50. A diferença é gravada na venda ao finalizar. Pix, cartão, cheque e duplicata continuam exatos.
- **Cliente deixou o troco:** a venda não muda de valor; as moedas entram no financeiro num lançamento separado, *Troco deixado pelo cliente* (categoria configurável em *Padrões* do financeiro). Cancelar a venda estorna.
- **Cliente deixou o troco:** quando o troco é menor que 1,00 e o cliente dispensa, marque essa opção. O valor fica registrado como dinheiro a mais no caixa.
- Clique em **Confirmar** para guardar os acertos e depois no **✓** para salvar a venda.

#### Venda a prazo (duplicata)

1. Preencha o campo **Duplicata** (a seta coloca o restante).
2. Clique no ícone de **lista** ao lado.
3. Escolha o **Parcelamento** e clique em **Processar**.
4. Confira **vencimentos e valores** e clique em **Confirmar**.

![Parcelas](img/25-venda-parcelas.png)

A **data-base** é o dia a partir do qual os prazos são contados. Toda duplicata precisa ter as parcelas informadas, e a soma delas deve ser igual ao valor do campo.

Na lista de acertos, cada parcela aparece numerada com o total, por exemplo **Duplicata 1/3**, **Duplicata 2/3** e **Duplicata 3/3**.

### Passo 5: finalizar

Confira cliente, itens, valores e acertos. Clique na **bandeira** (`F5`).

A venda passa a **Faturada**: baixa o estoque, registra o que foi pago na hora e cria as parcelas a receber. **Depois disso ela não pode mais ser alterada**, só cancelada.

Conforme a configuração da loja, produto sem saldo suficiente pode bloquear a venda ou pedir confirmação. A mensagem mostra o produto, o saldo e a quantidade. Quando a loja não permite estoque negativo, a mesma regra vale para as outras saídas (como transferência e devolução de compra) e para o faturamento de pedidos: o pedido não é faturado e a mensagem diz quais produtos faltam.

#### Desconto acima do máximo

Quando a loja define um **desconto máximo**, a venda com algum item acima dele só finaliza com liberação. A janela mostra o produto, o desconto dado e o máximo permitido. Preço digitado abaixo do preço do produto (ou da tabela da cidade do cliente) também conta como desconto.

Escolha o **motivo**, escreva a observação se pedida e use `F1` para informar a senha de liberação. `Esc` cancela: a venda não é finalizada. Para corrigir o preço, clique em **Salvar** (`F7`), altere o item e finalize de novo.

A liberação fica registrada em **Relatórios e análises > Cliente > Liberações de cliente**.

#### Aviso de pouco lucro

Quando o lucro da venda (preço vendido menos o custo dos produtos) fica **abaixo de 10%**, o sistema pergunta se deseja continuar, mostrando a margem. **Sim** finaliza a venda; **Não** volta para a venda. O vendedor de balcão vê apenas que o preço está abaixo do recomendado, sem o percentual.

#### Aviso de preço a prazo

O produto pode ter um preço à vista e um preço a prazo (mais alto). Quando a loja liga a opção, ao finalizar uma venda com **Duplicata** ou **Cheque** o sistema confere os itens: se algum estiver com preço **abaixo do preço a prazo** do produto, mostra a lista (produto, preço lançado e preço a prazo).

A opção tem três níveis:

- **Não** (padrão): não confere nada. A venda segue como sempre.
- **Confirma**: mostra a lista e pergunta **Deseja continuar assim mesmo?**. **Sim** finaliza a venda normalmente; **Não** volta para a venda (clique em **Salvar** (`F7`), corrija o preço do item e finalize de novo).
- **Bloqueia**: mostra a lista e **não deixa finalizar**. Corrija o preço do item ou o acerto (por exemplo, passe o valor para dinheiro ou Pix) e finalize de novo.

A conferência só vale para produtos que têm o preço a prazo **diferente** do preço à vista. Venda só em dinheiro, Pix ou cartão não é avisada nem bloqueada.

No aplicativo do vendedor a regra é a mesma: ao salvar o pedido, se o acerto tiver duplicata ou cheque e houver item abaixo do preço a prazo, o aplicativo **pergunta** (Confirma) ou **não deixa salvar** (Bloqueia). A opção chega ao aplicativo na sincronização e passa a valer na próxima vez que o vendedor entra.

Para escolher o nível: **Administração > Configuração** (senha do administrador), aba **Administrador**, opção **Venda a prazo com preço a vista (item)**. A opção já vem em **Não**.

![Aviso de preço a prazo na configuração](img/126-config-aviso-preco-prazo.png)

## Impressão

### Ao finalizar

Se a loja estiver configurada para imprimir, a venda abre na tela:

![Impressão da venda](img/27-venda-impressao.png)

Clique no ícone da **impressora** (no alto, à esquerda) para imprimir e em **Close** para fechar sem imprimir. A folha mostra os acertos, os produtos, os descontos e a observação.

Na venda a prazo, em seguida vêm as **promissórias**. Escolha o tipo de impressora:

![Tipo de impressora](img/27a-impressora.png)

![Promissórias, uma por parcela](img/27b-promissoria.png)

Imprima pelo ícone da impressora e peça a assinatura do cliente. Também é possível salvar o arquivo ou gerar PDF pelos ícones ao lado.

> Se a aba da venda ficar **em branco** depois da impressão, a venda foi gravada normalmente. Feche a aba no **✕** e abra a venda de novo pela lista. Não faça a venda outra vez.

### Reimprimir

Na lista de vendas, localize a venda e clique no ícone de impressora da linha:

![Escolher o que imprimir](img/65-escolher-impressao.png)

- **Lançamento:** a folha da venda.
- **Duplicatas:** as promissórias.
- **Etiqueta postagem:** etiqueta para envio.

Com a venda aberta na tela, o botão **Impressora** imprime a folha da venda.

Quando a venda tem duplicata, a folha mostra as parcelas logo abaixo do quadro **Acertos**: parcela (por exemplo 1/3), vencimento e valor, em ordem de vencimento e três parcelas por linha. Venda sem duplicata não traz essa tabela.

## Consultar vendas

![Lista de vendas](img/60-lista-vendas.png)

A lista abre pedindo um filtro. Escolha o campo, a condição, o valor e clique em **Aplicar**:

![Filtros](img/61-filtro-vendas.png)

- Dá para filtrar por número, data, cliente, condição de pagamento, desconto e outros.
- **Adicionar critério** combina filtros. No alto, escolha se a venda deve atender **todos** (E) ou **qualquer um** (OU).
- **Últimos 30 dias** (ou **Ctrl+3**) filtra pela data de hoje e dos 29 dias anteriores, sem precisar informar datas, e já aplica. O filtro salvo se atualiza sozinho: ao reabrir a lista em outro dia, ela mostra os 30 dias até aquele dia. A lista de compras tem a mesma opção.
- **Limpar** apaga os critérios.

Botões da lista: nova venda, ver a venda selecionada, **copiar**, **cancelar**, imprimir, filtrar e sair. A coluna **Acerto** mostra só como a venda foi paga (Din, Pix, Cart, Chq, Dupl), sem valores; vendas abertas ficam em branco. A venda feita no **PDV** aparece com o nome do caixa em **Caixa PDV** e o número em **Turno**; nas demais vendas essas colunas ficam em branco, e o operador está na coluna de usuário. Role a lista para a direita para ver observação, vendedor e usuário.

### Ver uma venda faturada

Selecione a venda e clique no **lápis**. Os dados aparecem somente para consulta.

![Venda faturada](img/62-venda-faturada.png)

O botão **$** mostra como ela foi paga e o ícone de lista mostra as parcelas:

![Consulta dos acertos](img/63-acerto-consulta.png)

Essa janela é só de **visualização**: uma faixa no alto da lista avisa que os pagamentos não podem ser alterados.

Se aparecer "Já há um lançamento aberto", feche a aba da outra venda antes.

Para saber se as parcelas já foram pagas, use a [consulta de receber](07-recebimentos.md#consultar-o-que-há-para-receber).

### Copiar uma venda

Útil quando o cliente pede "o mesmo da última vez". Selecione a venda e clique em **copiar**:

![Copiar venda](img/64-copiar-venda.png)

Marcado, mantém os preços e descontos antigos como sugestão. **Desmarcado, usa os preços atuais.** Confira tudo antes de salvar a nova venda.

## Alterar ou corrigir uma venda

| Situação | O que fazer |
|---|---|
| Ainda em digitação | Corrija normalmente, ou use **✗** para desistir |
| **Aberta** | Abra, clique no **lápis**, corrija e salve com **✓** |
| **Faturada** há até 5 dias | [Cancele](#cancelar-uma-venda) e faça de novo (a cópia ajuda) |
| **Faturada** há mais de 5 dias | Só por devolução: fale com o suporte |

## Emitir as NF-e de um romaneio de uma vez

Em **Operações > NF-e em lote por romaneio...**, escolha o romaneio. A lista mostra cada venda finalizada do vendedor na data do romaneio, com a situação da NF-e, e o resumo no topo diz quantas estão autorizadas e quantas ainda faltam.

![NF-e em lote por romaneio](img/110-nfe-lote-romaneio.png)

1. **Gerar rascunhos** cria o rascunho das vendas sem nota ou com nota rejeitada. A venda que não puder ser gerada fica com o motivo na coluna **Pendência / detalhe**: corrija e gere de novo.
2. A lista separa o **Rascunho** (pronto) do **Rascunho com pendência**, com o que falta. O rascunho guarda o cadastro do momento em que foi gerado: depois de corrigir o cliente ou o produto, use **Refazer rascunhos**. O transporte é mantido e nada é enviado.
3. **Enviar prontos** pede uma única confirmação e coloca os rascunhos prontos na fila de envio, reservando os números. A nota com problema é pulada e fica com o motivo; as outras seguem.
4. **Atualizar** mostra o resultado depois que a SEFAZ responder. Na nota rejeitada aparece o motivo da SEFAZ: corrija o cadastro e use **Gerar rascunhos**.

**SEFAZ fora do ar:** quando o sistema percebe que a SEFAZ parou de responder (duas consultas seguidas sem resposta, ou aviso de serviço paralisado), o administrador vê no sino a linha **SEFAZ indisponível desde (hora)**, com o motivo. As notas já enviadas ficam na fila e seguem sozinhas quando a SEFAZ voltar: **não emita a mesma nota de novo**. A linha some quando a SEFAZ volta a responder. Se o Telegram estiver configurado, o administrador com a opção **Avisos fiscais** marcada recebe também uma mensagem quando a SEFAZ cai e outra quando volta (no máximo uma de cada por dia), e um aviso por dia enquanto houver NF-e em contingência sem autorização há mais de 30 minutos ou rejeitada. "Sem resposta" também pode ser a internet da empresa: confira a conexão antes de ligar para o suporte. Se a venda não puder esperar, o administrador pode emitir a nota em **contingência**: em Operações > NF-e, escolha o rascunho, **Regularizar > Emitir em contingência (SVC)...**. A tela mostra a situação da SEFAZ, qual ambiente de contingência atende o seu estado (SVC-AN ou SVC-RS) e se esse ambiente está respondendo, e pede o **motivo** (15 a 255 caracteres) e **quando a contingência começou**. Depois de confirmar, o fluxo é o de sempre (número reservado e nota na fila), mas a nota sai pela SVC e o motivo e a hora seguem dentro do XML. Antes de reservar o número ainda dá para desistir: **Regularizar > Voltar para emissão normal**. Se a SEFAZ estiver respondendo, o sistema pergunta se você quer continuar mesmo assim. **Nesta versão a contingência SVC funciona só em homologação**; em produção o sistema avisa que ainda não está liberada. **Acompanhar as notas em contingência:** o sino mostra **Notas em contingência** quando há nota (NF-e ou NFC-e) sem autorização há mais de 30 minutos ou rejeitada; clicar na linha abre a tela de NF-e já filtrada. O botão **Contingência** da tela lista só as notas emitidas em contingência (coluna **Emissão**: SVC-AN, SVC-RS, EPEC ou Offline), e em **Mais > Relatório de contingências do período (CSV)** você gera a planilha do período para o contador. Nota autorizada pela SVC já vale: não precisa enviar de novo. **EPEC:** quando a SVC não resolve, o administrador pode usar **Regularizar > Emitir em contingência (EPEC)...**. O sistema registra um resumo da nota no Ambiente Nacional e só depois transmite a NF-e completa à SEFAZ da UF, sozinho, até ela voltar; com o EPEC registrado o DANFE pode ser impresso em papel comum. O EPEC não vale para emitente do Paraná e da Paraíba, e nesta versão funciona só em homologação.

O primeiro envio de uma série (quando a numeração ainda não foi definida) é feito pela tela **NF-e: documentos e envio**, por um administrador. Transporte e informações adicionais de uma nota específica continuam sendo ajustados no rascunho dela, antes do envio.

## Venda para consumidor final de outro estado

Se a empresa é do **Regime Normal** (ou do Simples acima do sublimite) e o cliente é de **outro estado** e **não contribuinte** do ICMS, a nota leva o **DIFAL**. O sistema calcula a partir da regra fiscal daquela UF de destino. Preencha na regra, com o contador:

| Campo | O que informar |
|---|---|
| **ICMS %** | a alíquota interestadual: 4, 7 ou 12 |
| **DIFAL: ICMS interno do destino %** | a alíquota interna do estado do cliente |
| **DIFAL: FCP do destino %** | o fundo de combate à pobreza do estado, ou zero |
| **DIFAL: base** | **SIMPLES** ou **POR_DENTRO**, conforme o contador |

Os três campos do DIFAL são preenchidos juntos, e nenhum vem pronto. Ao copiar uma regra para outra UF eles ficam em branco, porque cada estado tem os seus. Regra já usada em nota não se altera: crie uma nova revisão. Depois de cadastrar, gere o rascunho de novo.

Sem esses dados o envio é recusado com a mensagem "exige o DIFAL", e nenhum número é usado. Empresa do Simples Nacional ou MEI, item isento ou não tributado e entrega no estado da própria empresa não levam DIFAL.

Na nota emitida, os valores do DIFAL e do FCP aparecem nas **informações complementares** do DANFE.

**Na devolução dessa venda**, a SEFAZ aceita a nota de entrada sem o DIFAL, e é assim que ela sai. Se o contador pedir os valores, escolha em **Configuração fiscal > Notas de devolução**, no campo "DIFAL na nota de devolução de venda", em que lugar eles vão: no ICMS da UF de destino (como na venda) ou no da UF de origem. Base e alíquotas são copiadas da nota da venda, na proporção devolvida. Se a venda foi emitida por outro sistema, preencha os três campos do DIFAL na regra fiscal de devolução.

O sistema gera o DIFAL na nota, mas **não emite a guia de recolhimento**: combine com o contador como recolher.

### Mercadoria com ICMS-ST já retido

Para revender mercadoria que já veio com o ICMS retido por substituição tributária, use na regra fiscal o **CST 60** (Regime Normal) ou o **CSOSN 500** (Simples Nacional), com a alíquota de ICMS zero e o CFOP indicado pelo contador (em venda dentro do estado, em geral 5405). O valor da nota não muda.

- O produto precisa ter o **CEST** no cadastro; sem ele a NF-e é recusada antes do envio.
- Na NFC-e, o CFOP deve ser 5405, 5656, 5667 ou 5910.
- Venda a **outro estado** para consumidor final não contribuinte com esses códigos ainda não é emitida.
- A nota sai sem os valores retidos na compra. Algumas UFs os exigem na venda para revenda; se a SEFAZ recusar por falta deles (rejeição 938), fale com o suporte.

Quando a sua empresa é quem **cobra** o ICMS-ST do cliente (indústria, importador ou distribuidor substituto: CST 10, 30 e 70, CSOSN 201 e 202), o sistema ainda não emite a nota.

## Quando a nota não autoriza: contingência

**Contingência** é a emissão da NF-e por um caminho alternativo quando a SEFAZ do seu estado está fora do ar. Ela é uma decisão sua (de um administrador): o sistema nunca troca sozinho.

**Primeiro, não emita a nota de novo.** Nota enviada sem resposta fica na fila e o sistema consulta a SEFAZ sozinho. Emitir outra pode gerar duas notas para a mesma venda.

Se a SEFAZ continua fora do ar e o cliente não pode esperar:

1. Em **Operações > NF-e**, selecione o rascunho e abra o menu **Regularizar**.
2. Escolha **Emitir em contingência (SVC)...** (ou **(EPEC)**, quando o contador orientar). A tela mostra a situação da SEFAZ; se ela parece estar no ar, o sistema pergunta antes (a resposta padrão é Não).
3. Informe o **motivo** (de 15 a 255 letras) e confirme. O motivo fica gravado na nota.
4. Se desistir antes de enviar, use **Voltar para emissão normal**. Depois do envio a escolha não muda mais.

Na lista, a coluna **Emissão** mostra *Contingência* nessas notas, e o botão **Contingência** filtra só elas. O sino avisa quando alguma passou de 30 minutos sem autorização ou foi rejeitada: abra a nota e veja o motivo. Em **Mais** há o relatório (CSV) das contingências do período.

**O que fazer quando aparece:**

| Situação | O que fazer |
| --- | --- |
| Aguardando (SEFAZ ainda fora) | Nada: o sistema repete o envio sozinho |
| Autorizada | Nada: a nota está regular |
| Rejeitada | Leia o motivo da SEFAZ, corrija o cadastro e gere o rascunho de novo; chame o suporte se a SEFAZ disser que o número já foi usado |
| Sem resposta por horas | Confira a internet da empresa e ligue para o suporte; **não** emita outra nota |

Observações: só administrador faz isso; o menu fica desabilitado em produção até a liberação fiscal da sua empresa. No **PDV**, com a SEFAZ ou a internet fora do ar, **Ctrl+O** liga a **contingência offline da NFC-e** neste caixa: escolha um dos motivos (ou **Escrever outro motivo**, com 15 a 255 caracteres) e confirme com **S**. O topo da tela passa a mostrar *CONTINGÊNCIA OFFLINE* e as vendas seguintes saem como NFC-e offline: o cupom é impresso com a advertência *EMITIDA EM CONTINGÊNCIA / Pendente de autorização* assim que o sistema sela a nota, sem esperar a SEFAZ, e a nota é transmitida depois, quando a conexão voltar. **Ctrl+O** de novo volta à emissão normal; fechar o PDV também desliga. Nesta versão funciona só em homologação.

As NFC-e (cupom) do PDV também aparecem na lista de **Operações > NF-e**, com o tipo *NFC-e (cupom)*, para você acompanhar a situação, consultar, cancelar (dentro do prazo), descartar ou inutilizar o número. O envio e a impressão do cupom continuam sendo feitos pelo PDV; nelas ficam desabilitados o envio, a contingência SVC/EPEC, a carta de correção e o e-mail.

## Frente de caixa (PDV)

O PDV é a tela de venda rápida do balcão, para usar com o leitor de código de barras e o teclado.

**Abrir o PDV.** Use o atalho **ControleVendas PDV** ou, no sistema, **Operações > Saídas > PDV (frente de caixa)**. O PDV é um programa à parte: ele abre na própria tela de login, e o sistema continua aberto atrás.

**Abrir o caixa.** Sem turno aberto, **F12** abre o turno: informe o valor que está na gaveta para troco.

**Caixa livre.** Sem venda em andamento, a tela mostra *Caixa livre* (com a logo da empresa, quando configurada). Passe o primeiro produto para começar.

**Durante a venda:**

- O campo no alto recebe o código de barras, o código ou parte da descrição. `3*código` lança três unidades.
- Também dá para ler o **QR Code** do [catálogo impresso](04-produtos.md) com um leitor que leia QR Code: o produto entra direto. `3*` antes da leitura lança três unidades.
- A lista mostra cada item com a descrição e, embaixo, o código (e o lote). A coluna *Desconto* só aparece quando algum item tem desconto.
- À direita ficam o **total a pagar**, a quantidade de itens, o cliente (**F5**) e o CPF na nota (**F6**), e os botões **Receber (F10)**, **Em espera (F8)** e **Cancelar venda (F11)**.
- O rodapé mostra os atalhos mais usados no momento; também dá para clicar neles. **F1** abre a lista de todos os atalhos.

**Produto sem tributação.** Na loja que emite NFC-e, o produto sem NCM, origem ou regra de tributação não entra na venda: o PDV diz o nome dele e o que falta. O administrador pode liberar ali mesmo (quem não é administrador pede a senha de liberação); a venda é concluída e a NFC-e fica pendente até o cadastro ser completado. Falta de internet ou SEFAZ fora do ar não bloqueia a venda.

**Avisos e perguntas na tela.** No PDV eles aparecem grandes, no meio da tela, e funcionam assim:

- **Aviso** (por exemplo, *Produto não encontrado*): feche com **Esc** ou clicando em **OK**. O **Enter** não fecha, para o leitor de código de barras não passar por cima. Se ler um produto com o aviso aberto, a tela mostra *Leitura ignorada*: feche e passe o produto de novo.
- **Pergunta:** **S** responde **Sim** e **Esc** (ou **N**) responde **Não**. O botão escuro é a resposta do **Enter**. Quando a pergunta apaga ou força alguma coisa (descartar a venda, vender sem estoque, fechar o turno), o Enter responde **Não**.
- **Quantidade, troco e senha:** digite e confirme com **Enter**; **Esc** cancela. Um código de barras lido no lugar da quantidade ou do valor é recusado.
- **Motivo do cancelamento** (**F11**, **F7**): escolha na lista com as setas e confirme com **Enter**, ou dê dois cliques; **Esc** desiste. Uma leitura de código de barras não escolhe nem confirma o motivo.
- Recados como *Não há item para cancelar* aparecem numa faixa embaixo e somem sozinhos, sem parar o caixa.

**Receber (F10).** Informe o valor em **Dinheiro (F2)**, **Pix (F3)** ou **Cartão (F4)**. Os botões *Exato* e de valores redondos preenchem o dinheiro com um clique. A faixa de baixo mostra o **troco** ou quanto **falta**. O dinheiro é arredondado pela menor moeda do caixa, e **F7** marca que o cliente deixou o troco (ver os acertos acima). **F10** ou **Enter** conclui.

**Venda concluída.** A tela mostra o troco em destaque e a situação da NFC-e. **Enter** abre a próxima venda. Se você já passar no leitor o primeiro produto do próximo cliente com essa tela aberta, ela fecha e o produto entra na venda nova.

**Cupom direto na impressora.** Em **Ctrl+I**, escolha a impressora térmica deste caixa. O cupom sai sozinho quando a NFC-e é autorizada, sem mostrar o DANFE, com o aviso *Imprimindo...* na tela. **Ctrl+R** reimprime o da última venda. Para ver o cupom na tela antes, marque **Mostrar o cupom (DANFE) na tela em vez de imprimir direto**.

**Se o cupom não sair,** o sistema mostra o motivo (impressora desligada, sem papel, fila pausada, cupom parado na fila) e pergunta se quer tentar de novo. O que ficou parado na fila é apagado, para não sair duas vezes. Algumas impressoras não informam o estado ao Windows: confira sempre o papel.

**Se o PDV fechar no meio da venda.** O sistema guarda a venda a cada item. Ao tentar fechar com uma venda em andamento, ele pergunta antes (o padrão é **Não**). Se o programa fechar, travar ou o computador desligar, ao abrir o PDV de novo aparece a pergunta **Retomar essa venda?**, com a quantidade de itens, o valor e o horário. Respondendo **Sim**, os itens voltam com os preços, descontos, cliente e CPF. Respondendo **Não**, o sistema pede a confirmação e o **motivo**, como no **F11**; quem não é administrador também informa a senha de liberação. O descarte fica registrado. Sem o motivo ou a senha, a venda continua guardada e a pergunta volta. A venda só é oferecida no mesmo turno do caixa.

**Desconto e limite do operador.** **F4** dá desconto no item ou no total. O grupo de usuário pode ter um **desconto máximo no PDV** (**Administração > Grupos de Usuário**, campo *Desconto máximo no PDV (%)*; vazio = sem limite). O limite vale para cada item e para a venda inteira. Acima dele o PDV pede a **senha de liberação**; sem ela o desconto não entra. Cancelar um item depois de dar desconto no total aumenta o percentual, e o PDV confere de novo ao receber. O administrador não tem limite. O desconto máximo do produto continua valendo à parte.

**Terminais, consumidor e vendedor do caixa.** O administrador cadastra os caixas em **Terminais do PDV**. Além da série e da impressora, cada terminal pode ter:

![Terminais do PDV](img/pdv-terminais.png)

- **Consumidor padrão:** o cliente das vendas em que ninguém é identificado. Vazio, vale o consumidor geral.
- **Vendedor:** usado só quando o usuário que entrou **não** tem vendedor vinculado. Com vínculo, a venda sai no vendedor do usuário. O perfil restrito continua obrigado a ter o próprio.

### Sangria e suprimento

Com o caixa sem venda na tela, **Ctrl+S** registra dinheiro que sai da gaveta (**Sangria**) ou que entra nela (**Suprimento**), sem ser venda. Informe o valor e o motivo. Quem não é administrador também informa a senha de liberação. Lance sempre na hora: retirada sem lançamento aparece como falta no fechamento.

Com a impressora do cupom configurada (**Ctrl+I**), sai um **comprovante** com o valor, o motivo, quem lançou e as linhas de assinatura.

### Fechar o caixa (turno)

1. Conclua ou cancele a venda que estiver na tela e tecle **Ctrl+T**.
2. Se houver venda guardada ou em espera no turno, o sistema pergunta se pode descartar (o padrão é **Não**). Para descartar, informe o motivo (e a senha, se não for administrador). Respondendo **Não**, o turno continua aberto: retome a venda (**F9** nas vendas em espera).
3. Conte a gaveta e informe o **dinheiro** (com o troco inicial), o total em **Pix** e o total em **cartão** (pelos comprovantes). O sistema não mostra quanto deveria haver.
4. Confirme. **Depois de fechado não dá para alterar.**

Fecha o turno quem o abriu. Se essa pessoa não puder, um administrador entra no mesmo caixa e usa **Ctrl+T**.

O administrador vê o esperado, o contado e a diferença logo depois de fechar e, a qualquer momento, em **Ctrl+Shift+T** (Conferência dos turnos). Diferença negativa é falta; positiva é sobra.

**Comprovante do fechamento.** Ao fechar, a impressora do caixa imprime os valores contados, as sangrias e suprimentos do turno e as linhas de assinatura, **sem** o esperado. O administrador reimprime, com esperado e diferença, pelo botão **Imprimir turno** da conferência. Se o papel não sair, o sistema avisa e pergunta se quer tentar de novo; o lançamento continua gravado.

Ao abrir, o PDV também:

- oferece imprimir o **cupom** da última venda, se ele não chegou a sair;
- reenvia as **NFC-e que ficaram pendentes**;
- avisa se a **contingência offline** estava ligada: ela volta **desligada**, e é preciso ligar de novo (**Ctrl+O**) se a SEFAZ continuar fora do ar.

### Conferir os turnos pela retaguarda

O administrador consulta os turnos sem ir ao caixa em **Operações > Saídas > Turnos de caixa (PDV)**.

![Turnos de caixa](img/pdv-turnos-retaguarda.png)

1. Escolha o período de abertura, o **caixa**, o **operador** e a **situação** e clique em **Consultar**. Os turnos abertos aparecem mesmo que tenham começado antes do período.
2. Na lista de cima, cada turno mostra as vendas, o total vendido, as sangrias, os suprimentos e a **diferença** do fechamento (vermelho é falta).
3. Embaixo, para o turno escolhido:
   - **Conferência:** esperado, contado e diferença por forma de pagamento. No turno aberto aparece só o esperado até agora.
   - **Sangrias e suprimentos:** valor, motivo e quem lançou.
   - **Vendas:** total e formas de pagamento de cada venda e, quando cancelada, quando, por quem e o motivo.
4. **Imprimir fechamento** imprime o comprovante do turno fechado, com esperado e diferença.

A coluna **Canc. após fechar** conta as vendas do turno canceladas depois do fechamento. O esperado gravado não muda nesse caso: confira se o dinheiro foi devolvido ao cliente.

#### Conferência do gerente

Depois do fechamento, o administrador confere o turno, explica sobra ou falta e diz para onde foi cada sangria.

![Conferência do turno](img/pdv-conferencia-turno.png)

1. Selecione o turno **fechado** e clique em **Conferir turno**.
2. Havendo diferença, escreva a **justificativa** (obrigatória).
3. Confira a **conta do caixa**: é a conta de onde saiu a sangria e onde entrou o suprimento. Quando a diferença de dinheiro vai ser lançada, escolha também a **categoria da falta** ou **da sobra**; na próxima conferência o sistema já sugere a mesma.
4. Selecione cada linha e escolha o **destino** da sangria ou a **origem** do suprimento:
   - **Transferir para** (ou **Veio de**) uma conta: cofre ou banco. É transferência: muda o saldo das duas contas e não conta como despesa.
   - **Despesa** (só na sangria): o dinheiro foi gasto. Escolha a categoria.
   - **Não lançar:** nada vai para o financeiro, por exemplo quando já foi lançado à mão.
5. Clique em **Conferir** e confirme. **A conferência não pode ser alterada nem desfeita.**

A falta de dinheiro vira uma saída na conta do caixa e a sobra, uma entrada. Para só registrar a justificativa, sem lançar, desmarque em **Configuração > Outras** a opção **Conferência do turno: lançar no financeiro a diferença de dinheiro**. Diferença de Pix e de cartão é sempre só justificada.

A coluna **Conferido em** mostra os turnos já conferidos; o rodapé mostra quem conferiu e a justificativa. O fechamento do caixa não muda.

### Conferir cancelamentos e descontos do PDV

O administrador consulta o que foi cancelado ou liberado no caixa em **Operações > Saídas > Cancelamentos e descontos (PDV)**.

![Cancelamentos e descontos do PDV](img/pdv-cancelamentos-retaguarda.png)

Escolha o **período**, o **caixa** e o **operador do caixa** e clique em **Consultar**. O rodapé soma a aba que está aberta.

- **Itens cancelados:** itens retirados antes do recebimento, um a um (**Item**) ou porque a venda em andamento foi descartada (**Venda descartada**). Mostra o motivo, quem cancelou e como foi autorizado: pelo próprio **Administrador** ou com a **Senha de liberação**. O sistema não registra quem digitou a senha.
- **Vendas canceladas:** vendas do PDV finalizadas e depois canceladas, com o motivo e quem cancelou. As canceladas depois do fechamento do turno (**Após fechar**) aparecem em vermelho.
- **Descontos liberados:** descontos acima do máximo do produto que passaram com motivo e senha, e descontos acima do limite do operador liberados com a senha. Descontos dentro dos limites não aparecem.

### Resumo do dia do PDV

Para fechar o dia da loja, o administrador abre **Operações > Saídas > Resumo do dia (PDV)**, escolhe o **dia** e clica em **Consultar**.

![Resumo do dia do PDV](img/pdv-resumo-do-dia.png)

- **Cartões:** total vendido, dinheiro (com as sangrias e suprimentos do dia), Pix e cartão, e a falta ou sobra dos turnos fechados no dia.
- **Por caixa:** as mesmas contas caixa a caixa, com a linha **Total**. Venda cancelada não entra.
- **Fluxo de caixa:** compara o que foi recebido nas vendas do dia com o que foi lançado no financeiro para elas. A diferença normal é **zero**; fora disso, confira em **Financeiro > Lançamentos Financeiros**. Também mostra os estornos de vendas do PDV canceladas no dia (mesmo que a venda seja de outro dia), a falta ou sobra lançada e as sangrias lançadas como despesa.
- **Turnos do dia:** quais ainda estão **abertos** ou **falta conferir**. O rodapé avisa quantos são.

Para conferir ou imprimir um turno, use **Turnos de caixa (PDV)**.

## Cancelar uma venda

Venda **não se exclui**: para desfazer uma venda existe o **cancelamento**. Na lista, clique na **lixeira** da linha (ou selecione e use o botão de cancelar). Escolha o motivo:

![Motivo do cancelamento](img/28-venda-cancelar.png)

Confirme. O sistema cancela a venda e as duplicatas dela, devolve os produtos ao estoque e estorna no financeiro o que foi pago na hora.

![Venda cancelada](img/28c-venda-cancelada.png)

A venda **não desaparece**: fica como **Cancelada**, com o motivo registrado. Se o cliente pagou em dinheiro, cartão ou Pix, **a devolução do dinheiro é feita por você**: o sistema só registra.

**Venda ainda aberta** (guardada para depois, sem finalizar) também se cancela assim, pela lixeira: o sistema pede o motivo, confirma e a venda passa a **Cancelada**. Como o estoque e o financeiro ainda não tinham sido movimentados, nada é devolvido nem estornado, e o prazo de 5 dias não vale para ela.

### Quando o sistema não deixa cancelar

**Venda com NF-e emitida:** antes de pedir o motivo, o sistema avisa e mostra o caminho. Se a nota foi autorizada há menos de 24 horas, cancele primeiro a NF-e (Operações > NF-e), espere a SEFAZ aceitar e só então cancele a venda; o aviso oferece abrir a lista de NF-e. Passado o prazo da nota, a venda não pode mais ser cancelada: o aviso oferece abrir a devolução de venda. Se a nota ainda está em andamento na SEFAZ, aguarde o retorno e tente de novo.

**Venda criada por uma contagem de estoque** (observação *AJUSTE DE CONTAGEM*): é o próprio acerto da falta encontrada e não pode ser cancelada; o sistema informa o número da contagem. Para corrigir o saldo, faça outra contagem. O mesmo vale para a entrada criada pela sobra, que não pode ser estornada.

**1. Já houve recebimento de parcela** (mesmo parcial):

![Cancelamento bloqueado](img/28a-cancelar-bloqueado.png)

Faça nesta ordem:

1. **Financeiro > Receber > Estorno de Recebimento.**
2. Clique na lupa, selecione o recebimento e clique na **seta vermelha**.
3. Confirme e escreva o motivo (**no mínimo 15 letras**).
4. Volte à lista de vendas e cancele.

![Confirmação do estorno](img/28b-estorno-confirma.png)

**2. A venda foi finalizada há mais de 5 dias.** Não há como cancelar, nem pelo administrador. O caminho é a **devolução de venda**.

**3. A venda já tem devolução.** O que foi devolvido já voltou ao estoque, por isso o sistema não deixa cancelar e informa o número da devolução. Se o cancelamento for mesmo necessário, primeiro estorne a devolução (ou exclua, se ela ainda estiver aberta) e depois cancele a venda.

## Mensagens comuns

| Mensagem | O que fazer |
|---|---|
| "O total acertado é menor que o valor da venda" | Abra os acertos e complete o pagamento |
| "O valor do troco mudou" | A venda foi alterada: abra os acertos e confirme de novo |
| "Informe as parcelas antes de confirmar" | Clique no ícone de lista da duplicata e processe |
| "O total das duplicatas não bate..." | Processe as parcelas de novo |
| "Salve a saída antes de gerar o QR code Pix" | Salve a venda e abra os acertos |
| "Esta venda tem parcelas já baixadas (recebidas)..." | [Estorne o recebimento](#quando-o-sistema-não-deixa-cancelar) |
| "Já há um lançamento aberto" | Feche a aba da outra venda |

## Lotes e validade

Produtos com controle de lotes seguem as regras de [Lote e validade](25-lote-e-validade.md). Confira as quantidades e a validade antes de finalizar.
