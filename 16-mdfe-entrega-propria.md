# 16. MDF-e para entrega própria

[Voltar ao índice](README.md)

O MDF-e reúne as NF-e transportadas em uma viagem. Use esta rotina quando a empresa levar as mercadorias em veículo próprio e a operação exigir o manifesto. Confirme com a contabilidade quando a emissão é obrigatória para a rota.

![Lista de viagens MDF-e](img/80-mdfe-entrega-propria.png)

## Criar e emitir

Abra **Lançamentos > Saídas > MDF-e: entregas próprias** e escolha **Novo rascunho**. Informe o romaneio, a placa e as UFs de carregamento e descarregamento. O sistema vincula as NF-e modelo 55 autorizadas do vendedor e da data do romaneio; confira a quantidade antes de continuar.

Escolha `homologacao` para testes. A opção `producao` tem validade fiscal: só fica disponível quando a empresa já liberou a emissão em produção, e exige uma confirmação adicional.

Selecione **Emitir MDF-e** no rascunho e informe motorista, veículo, peso líquido, produto predominante e os dados do seguro e da averbação. O valor da carga é calculado a partir do XML autorizado das NF-e. O sistema prepara os dados fiscais; o processador fiscal assina e transmite o manifesto. Atualize a lista para acompanhar o retorno da SEFAZ.

O cadastro da empresa precisa ter CNPJ, inscrição estadual e endereço fiscal completos. Cada NF-e precisa ter XML autorizado e município de entrega informado. Corrija esses dados antes de emitir se a rotina apontar uma pendência.

## Consultar, cancelar e encerrar

- **Consultar** solicita a situação atual à SEFAZ quando a autorização ainda está pendente ou o MDF-e já foi autorizado.
- **Cancelar MDF-e** pede o motivo e envia o evento de cancelamento para processamento. O motivo deve ter pelo menos 15 caracteres.
- **Encerrar MDF-e** pede o município IBGE em que a viagem terminou e envia o evento de encerramento.

Depois de finalizar o retorno do romaneio, se houver um MDF-e autorizado para aquela viagem, o sistema oferece enfileirar o encerramento. Confira o município de retorno antes de confirmar. A contagem de mercadorias devolvidas continua sendo informada na rotina de retorno do romaneio.

Situações como **transmitindo**, **retorno pendente** ou **rejeitado** ficam visíveis na lista. Para uma rejeição, confira o motivo, use **Reabrir rejeitado**, corrija placa, UFs ou ambiente e prepare o envio novamente. Os dados de motorista, veículo, carga e seguro são solicitados de novo ao emitir. Não crie outro manifesto enquanto uma transmissão estiver com retorno pendente.

## Imprimir o DAMDFE

Selecione um MDF-e autorizado, encerrado ou cancelado e escolha **Imprimir DAMDFE**. O sistema gera e abre o documento auxiliar em PDF usando o XML autorizado gravado no manifesto. O botão fica ativo somente para esses estados; rascunho, rejeição ou XML sem protocolo não gera o documento.
