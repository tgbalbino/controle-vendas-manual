# 17. Notas recebidas e manifestação

[Voltar ao índice](README.md)

As NF-e recebidas são as notas emitidas por fornecedores para a sua empresa. Elas podem aparecer antes de existir uma compra cadastrada. Consultar uma nota, baixar seu XML e lançar a compra são etapas diferentes de manifestar a operação.

## Responsável técnico das notas emitidas

Na **Configuração fiscal NF-e/NFC-e**, um administrador pode abrir **Responsável técnico** e cadastrar o CNPJ, o contato, o e-mail e o telefone com DDD do desenvolvedor do sistema para a empresa atual. Consulte o contador sobre a obrigatoriedade para a empresa e marque a opção correspondente. Os quatro campos são necessários quando houver cadastro; para removê-lo, use **Remover** e confirme.

A configuração apresenta campos separados para os IDs de homologação e produção.

Se a UF exigir CSRT, marque essa condição, informe os IDs de dois dígitos para homologação e produção e solicite ao administrador do servidor fiscal que cadastre os segredos correspondentes no próprio servidor. Cada ambiente usa seu próprio ID e segredo. Não informe o segredo nos campos de contato. Sem ele, o processador impede a assinatura e o envio. A configuração não habilita a produção fiscal.

## Consultar notas recebidas

Abra **Operações > NF-e: documentos e envio** e escolha **Recebidas**. A aba **Emissão própria** continua reunindo as notas emitidas pela sua empresa.

![Consulta de notas recebidas](img/17-notas-recebidas.png)

Use **Pesquisar** para consultar por emitente, chave, situação, manifestação ou período. Escolha se o período usa emissão ou autorização. A chave exata permite localizar a nota fora do período. Também é possível consultar notas sem compra vinculada ou que ainda têm somente um resumo.

A lista mostra até 100 notas por página. Use **Página anterior** e **Próxima página** para navegar. Os totais acima da lista consideram todas as notas do filtro, inclusive as outras páginas. **Atualizar lista** relê os dados já recebidos pelo sistema. **Buscar na SEFAZ** registra a solicitação para o serviço fiscal; a mensagem informa a próxima consulta permitida, quando disponível. A busca respeita a espera do serviço e depende do certificado e da configuração do host. Clicar novamente não antecipa esse prazo.

Em **Detalhes / histórico**, confira identificação, valor, situação, eventos e XML. A aba **Solicitações / respostas** mostra os pedidos recentes, a próxima conferência e a resposta do serviço. Um resumo informa a existência da nota; ele ainda não contém todos os itens do XML completo.

## Pendências

A aba **Pendências de recebidas** destaca notas sem conclusão, situação ainda não verificada e solicitações com falha ou resposta a conferir. O filtro **A vencer em 7 dias** e a coluna de prazo usam o prazo para confirmar; desconhecimento e operação não realizada podem ter outros limites.

Prazo encerrado não significa que o programa enviou uma confirmação. Confira o histórico e trate o caso com o responsável fiscal.

## Conferir o enquadramento

Antes de manifestar, um usuário autorizado informa o **Enquadramento** conforme a atividade da empresa e a operação, com orientação do contador. Escolha regra geral ou hipótese do Anexo II e registre o motivo. Quando aplicável, informe a destinação a área incentivada.

Se faltarem informações, mantenha **Pendente de conferência**. Não escolha regra geral apenas para habilitar a ação. O sistema registra quem fez a conferência e o motivo.

## Manifestar uma operação

Selecione a nota e clique em **Manifestar**. O menu oferece as ações permitidas para a nota, a situação, o prazo e o seu usuário.

| Ação | Quando usar |
|---|---|
| Ciência da emissão | Você conhece a existência da nota e ainda está conferindo a operação. Não confirma recebimento. |
| Confirmar operação | A operação e o recebimento foram conferidos. A confirmação impede o emitente de cancelar a NF-e. |
| Desconhecer operação | Sua empresa não reconhece aquela operação. |
| Operação não realizada | Sua empresa reconhece a negociação, mas ela não ocorreu. Informe o motivo solicitado. |

Confira os dados e o evento antes de confirmar. O motivo de operação não realizada deve ter de 15 a 255 caracteres. O sistema registra uma **solicitação**: a manifestação só está concluída quando houver protocolo aceito.

Se aparecer **Conferindo resposta**, aguarde a reconciliação. Não crie outra decisão para substituir uma resposta incerta. Retificações exigem permissão própria, sequência disponível e prazo válido; quando permitidas, o menu identifica a ação como **Retificar**.

Importar XML ou finalizar uma compra não confirma a operação automaticamente. Manifestar também não altera estoque, parcelas ou pagamentos.

## Comprar e conferir a mesma nota

Na consulta de compras e na compra aberta, **NF-e / Manifestação** abre a nota correspondente na mesma consulta fiscal. A compra precisa ter uma chave fiscal confiável, e a nota precisa ter sido recebida pelo sistema. Se houver correspondências em ambientes diferentes, confira o ambiente na aba Recebidas.

Em Recebidas, **Vincular compra** permite escolher uma compra já cadastrada. O sistema confere chave e fornecedor e impede associar a compra a outra nota ou ambiente. Esse vínculo não lança itens, estoque ou parcelas. **Abrir compra** mostra a compra vinculada.

**Exportar XML** salva o XML completo disponível; se houver apenas resumo, o nome do arquivo indica isso. Resumo não contém os itens necessários para importar uma compra. O vínculo com compra e a exportação não manifestam a operação. O importador de itens depende do fluxo de importação disponível na instalação; esta tela não cria compras automaticamente.

O sino mostra **NF-e recebidas a conferir (produção)**. Ao clicar, abre as pendências do ambiente de produção com filtro temporário. Confira os prazos e as respostas no histórico; a notificação não confirma operações.

## Configuração e permissões

O administrador usa **Configurar recebidas** para habilitar recebimento e solicitações de manifestação. O serviço fiscal também precisa estar configurado e disponível para a empresa. A habilitação de recebidas é independente da emissão de notas próprias.

No [grupo de usuário](10-usuarios.md#1-grupos-o-que-cada-um-pode-usar), **Manifestar NF-e recebida** autoriza solicitar manifestações; **Retificar manifestação de NF-e** autoriza alterar uma conclusão nas condições permitidas. Somente consultar ou emitir nota própria não concede essas permissões.

O ambiente escolhido aparece no filtro. Notas de homologação são de teste e não têm valor fiscal. A operação em produção depende da liberação da empresa e do serviço. Se uma ação estiver indisponível, confira o motivo mostrado abaixo da lista e procure o administrador quando necessário.
