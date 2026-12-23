# 16. MDF-e para entrega própria

[Voltar ao índice](README.md)

O MDF-e reúne as NF-e transportadas em uma viagem. Use esta rotina quando a empresa levar as mercadorias em veículo próprio e a operação exigir o manifesto. Confirme com a contabilidade quando a emissão é obrigatória para a rota.

![Lista de viagens MDF-e](img/80-mdfe-entrega-propria.png)

## Criar e emitir

Abra **Lançamentos > Saídas > MDF-e: entregas próprias** e escolha **Novo rascunho**. Na tela que abre, escolha o romaneio na lista, informe a série, a placa, a UF da placa e a UF de descarregamento (a série vem com a última usada). A lista mostra só os romaneios ainda sem MDF-e (um MDF-e **cancelado** não conta: o romaneio volta para a lista) e com NF-e modelo 55 autorizada do mesmo vendedor e da mesma data, o mais recente primeiro, com a data, o vendedor e a quantidade de NF-e. O ambiente (homologação ou produção) não é pedido aqui: vem da **Administração > Configuração fiscal NF-e/NFC-e/MDF-e**, a mesma da NF-e, e o certificado A1 também. A troca para produção é feita nessa tela por um usuário ROOT, com a chave de produção e uma confirmação. A UF de descarregamento precisa ser a UF de entrega das NF-e: se houver NF-e entregue em outra UF, o sistema avisa e não cria o rascunho (cada UF pede um MDF-e próprio). Cada romaneio tem uma única viagem ativa: se já existir, o sistema mostra o número e a situação. Se houver vendas do romaneio sem NF-e autorizada, o sistema mostra os números delas antes de criar o rascunho; responda **Não**, emita as notas que faltam e crie o MDF-e depois. Na venda de **retirada** (sem endereço de entrega), o município de descarga é o do cadastro do cliente gravado na NF-e. O sistema vincula as NF-e modelo 55 autorizadas do vendedor e da data do romaneio; confira a quantidade antes de continuar. Só entram NF-e **do mesmo ambiente** do MDF-e (homologação com homologação, produção com produção). A numeração do MDF-e é própria de cada empresa, série e ambiente: a série 1 de produção e a de homologação têm sequências separadas. **Empresa que emitia MDF-e em outro sistema:** no primeiro envio de cada série e ambiente, um administrador informa o **último número já emitido** pelo sistema anterior (0 se nunca emitiu); o próximo MDF-e usa o seguinte. O número não pode ser menor que o maior já gravado aqui e, depois de definido, não muda mais. Quem não é administrador vê o aviso para pedir o primeiro envio a um administrador.

Ao **cancelar uma NF-e** que está num MDF-e ainda não cancelado nem encerrado (em Notas fiscais), o sistema avisa e pergunta se quer continuar: o correto é cancelar o MDF-e, ou tirar a nota dele, antes.

![Novo MDF-e](img/81-mdfe-novo-rascunho.png)

Escolha **Homologação** para testes. A opção **Produção** tem validade fiscal: só fica disponível quando a empresa já liberou a emissão em produção, e exige uma confirmação adicional.

Selecione **Emitir MDF-e** no rascunho. A tela **Dados de transporte do MDF-e** reúne motorista (nome e CPF), veículo (RENAVAM, tara, capacidade, rodado e carroceria), carga (produto predominante e peso) e seguro (seguradora, CNPJ, apólice e averbação). Os campos obrigatórios têm asterisco vermelho e o sistema mostra tudo o que precisa de correção de uma vez. Se já houve MDF-e para a mesma placa, os dados vêm preenchidos a partir do último: confira motorista, peso e apólice. Se a placa estiver cadastrada em **Cadastros...** (veja abaixo), o veículo, o motorista padrão, o produto padrão e o seguro vigente vêm dos cadastros e o aviso no topo da tela informa isso; só o peso da carga é digitado a cada viagem. O valor da carga é calculado a partir do XML autorizado das NF-e. O sistema prepara os dados fiscais; o processador fiscal assina e transmite o manifesto. Atualize a lista para acompanhar o retorno da SEFAZ.

![Dados de transporte do MDF-e](img/82-mdfe-transporte.png)

O cadastro da empresa precisa ter CNPJ, inscrição estadual e endereço fiscal completos. Cada NF-e precisa ter XML autorizado e município de entrega informado. Corrija esses dados antes de emitir se a rotina apontar uma pendência.

## Cadastros do MDF-e: veículo, motorista e seguro

Para não digitar tudo a cada viagem, use o botão **Cadastros...** da lista de MDF-e. A tela tem três abas:

![Cadastros do MDF-e](img/111-mdfe-cadastros.png)

- **Veículos**: placa, UF, RENAVAM, tara, capacidade, rodado, carroceria, produto padrão da carga e o motorista padrão do veículo.
- **Motoristas**: nome e CPF (validado).
- **Seguros**: seguradora, CNPJ, apólice, averbação e validade. O seguro vencido deixa de ser sugerido; quando há mais de um vigente, vale o cadastrado por último.

Use **Novo**, **Alterar** (ou dois cliques na linha) e **Inativar/Reativar**: o cadastro inativo some das sugestões, mas não se perde. Placa, CPF e apólice não se repetem na mesma empresa. Os dados vindos dos cadastros podem ser corrigidos no diálogo de transporte antes de emitir.

## Consultar, cancelar e encerrar

- **Consultar** solicita a situação atual à SEFAZ quando a autorização ainda está pendente ou o MDF-e já foi autorizado. Se a SEFAZ não responder, o MDF-e já autorizado continua autorizado.
- Quando o envio, o cancelamento ou o encerramento fica sem resposta, o sistema confere a situação na SEFAZ depois de alguns minutos. Se a SEFAZ informar que não registrou o cancelamento ou o encerramento, peça novamente.
- Se a SEFAZ estiver fora do ar ou paralisada no envio, o MDF-e fica como **retorno pendente**, não como rejeitado. O sistema envia de novo sozinho quando a SEFAZ confirmar que não recebeu o manifesto. Depois de 24 horas da emissão ele para de tentar e marca como rejeitado: confira a viagem, use **Reabrir rejeitado** e envie de novo.
- **MDF-e autorizado e ainda não encerrado:** a lista mostra uma faixa no topo com a quantidade e as placas, e a coluna **Encerrar até** traz o prazo de 30 dias contado da autorização. A linha fica amarela quando faltam 5 dias ou menos e vermelha depois do prazo. Encerre ao fim de cada viagem, pois a SEFAZ não aceita novo MDF-e para a mesma placa enquanto o anterior estiver aberto.
- **Cancelar MDF-e** abre uma tela com o motivo (mínimo de 15 caracteres, com contador) e pede uma confirmação final, pois não pode ser desfeito. A SEFAZ só aceita o cancelamento até 24 horas após a autorização e antes do início da viagem; depois disso, encerre o MDF-e.
- **Encerrar MDF-e** abre uma tela com os municípios de descarga das NF-e da viagem para escolher o município de encerramento. Para outro município, escolha **Outro município** e informe o código IBGE (o sistema confere se ele existe). A data do encerramento é a de hoje.
- Se a SEFAZ estiver fora do ar ou paralisada quando você pede o **cancelamento** ou o **encerramento**, o pedido fica como sem resposta e o sistema o reenvia sozinho até a SEFAZ responder; não precisa pedir de novo. Se a SEFAZ responder recusando por regra, o pedido fica rejeitado e o motivo aparece na tela.

![Cancelar MDF-e](img/83-mdfe-cancelar.png)

![Encerrar MDF-e](img/84-mdfe-encerrar.png)

Depois de finalizar o retorno do romaneio, se houver um MDF-e autorizado para aquela viagem, o sistema abre a tela de encerramento já com o município da empresa selecionado. Confira o município antes de confirmar. A contagem de mercadorias devolvidas continua sendo informada na rotina de retorno do romaneio.

Situações como **transmitindo**, **retorno pendente** ou **rejeitado** ficam visíveis na lista. Para uma rejeição, confira o motivo, use **Reabrir rejeitado**, corrija placa ou UFs na tela que abre (romaneio e série ficam bloqueados) e prepare o envio novamente. Os dados de motorista, veículo, carga e seguro são solicitados de novo ao emitir. Não crie outro manifesto enquanto uma transmissão estiver com retorno pendente.

## Ver e exportar os XML

Selecione o MDF-e e clique em **XML...**. A tela mostra o protocolo e o último retorno da SEFAZ e lista o que existe daquela viagem: o MDF-e enviado, a resposta da SEFAZ, o MDF-e autorizado com protocolo e, se houver, o cancelamento ou encerramento (enviado e retorno). Use **Exportar este XML...** para salvar um arquivo ou **Exportar todos...** para escolher uma pasta, por exemplo para mandar à contabilidade.

MDF-e transmitido antes desta versão não tem a resposta da SEFAZ nem o XML dos eventos enviados guardados.

## Imprimir o DAMDFE

Selecione um MDF-e autorizado, encerrado ou cancelado e escolha **Imprimir DAMDFE**. O sistema gera o documento auxiliar em PDF, com o XML autorizado gravado no manifesto, e o mostra numa janela do próprio sistema. O botão fica ativo somente para esses estados; rascunho, rejeição ou XML sem protocolo não gera o documento. O DAMDFE de um MDF-e cancelado ou encerrado sai com o aviso em **Observações**; o cancelado não tem validade.

## Imprimir o DANFE (uma ou várias notas)

Na tela **NF-e**, o DANFE e a etiqueta abrem numa janela do próprio sistema, com os botões **Imprimir** (ou Ctrl+P), **Salvar como...**, **Abrir fora** (no programa de PDF do computador) e **Fechar**.

Para imprimir várias de uma vez, marque as notas na caixa à esquerda de cada linha (a caixa do cabeçalho marca todas) e clique em **DANFE (n)**, ou escolha **DANFE** ou **DANFE etiqueta** no menu de uma das linhas marcadas. Todas saem num só documento, cada nota começando em página nova, até 100 por vez. Notas sem DANFE (rascunho, rejeitada, descartada) são avisadas e ficam de fora.

Se a impressora for frente e verso, marque **Cada documento em folha nova** para uma nota não começar no verso da outra. Etiquetas e folhas A4 são impressas separadamente.
