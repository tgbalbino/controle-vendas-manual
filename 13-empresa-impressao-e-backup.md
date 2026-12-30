# 13. Dados da empresa, impressão e backup

[Voltar ao índice](README.md)

## Dados da empresa

Menu **Administração > Empresa**.

![Dados da empresa](img/74-empresa.png)

Confira **razão social, nome fantasia, endereço, telefone e e-mail**: são os dados que identificam a loja nos documentos. Altere pelo próprio cadastro e salve no **✓**.

**CNPJ, dados fiscais e estoques:** não altere sem o suporte. A licença do sistema depende do CNPJ.

## Impressão

- A impressora precisa estar instalada e funcionando no Windows de cada computador que vai imprimir.
- Faça uma venda de teste e confira a folha antes do primeiro dia.
- Como imprimir e reimprimir: [Vendas](06-vendas.md#impressão). O recibo de recebimento abre no navegador: [Recebimentos](07-recebimentos.md#3-recibo).
- **Logotipo e opções de impressão** ficam nas configurações do sistema, protegidas pela senha do administrador. Peça ao suporte.

## Backup (cópia de segurança)

O backup é a sua garantia se o computador estragar, for furtado ou pegar vírus. **Cuidar do backup é responsabilidade da própria empresa:** defina uma pessoa responsável por conferir e guardar as cópias.

### Backup automático

O **computador principal** (onde ficam os dados) faz o backup sozinho **todos os dias, às 12h e às 18h**. Se ele estiver desligado nesse horário, o backup é feito quando ligar. As cópias ficam na pasta **Backup** da instalação (normalmente `C:\ControleVendas\Backup`), e o sistema mantém as 30 mais recentes.

Para conferir, abra **Administração > Backup**: a tela mostra a data do **último backup conferido** e avisa em vermelho se a última tentativa falhou. Confira ao menos uma vez por semana. Se a data estiver velha ou nunca aparecer, chame o suporte.

### Fazer um backup agora

Somente no computador principal. Nos outros computadores o menu não aparece.

1. Abra **Administração > Backup**.
2. Confira a **Pasta do backup feito agora**.
3. Clique em **Fazer backup agora** e aguarde a mensagem de sucesso. Os outros computadores podem continuar usando o sistema.

### Leve uma cópia para fora

O backup automático fica **no mesmo computador**. Copie o arquivo mais recente (termina em `.zip`) para um pendrive, HD externo ou nuvem, ao menos uma vez por semana. O suporte pode configurar a cópia automática para um segundo disco.

### Cuidados

- Cópia que fica só no mesmo computador não protege contra defeito ou furto.
- Guarde os arquivos com cuidado: eles contêm os dados dos clientes.
- Para **recuperar** um backup, chame o suporte. Não tente por conta própria.

## Módulos da sua licença

Além do sistema base (cadastros, vendas, orçamentos, compras, estoque, contas a receber e a pagar, comissões, relatórios e backup), a licença pode ter módulos. O que não foi contratado não aparece no sistema.

Para ver os seus, abra **Sobre**: os **Módulos liberados** aparecem em etiquetas verdes. Uma mudança no contrato chega sozinha em algumas horas: com o sistema aberto e a internet funcionando, a licença é consultada de novo quando a última consulta passa de 4 horas. Para receber na hora, abra **Administração > Licenciamento**, clique em **Confirmar** e depois feche e abra o sistema.

| Módulo | O que libera |
|---|---|
| Fiscal | Nota fiscal (NF-e e NFC-e), notas recebidas e manifestação, regras de impostos |
| PDV | Frente de caixa |
| Força de vendas | Pedidos do aplicativo do vendedor e envio de dados para ele |
| Logística | Romaneio, retorno, dashboard de romaneio e MDF-e (o MDF-e também precisa do Fiscal) |
| Ordem de serviço | Ordens de serviço, serviços e relatório de OS |
| Boletos | Convênios e emissão de boletos |
| Cashback | Geração de saldo de cashback e avisos por WhatsApp e e-mail |

### O que continua mesmo sem o módulo

Nada do que já foi feito se perde.

- **Notas, pedidos, romaneios, ordens de serviço e boletos que já existem** continuam na consulta, para você acompanhar e encerrar. Só não se cria um novo.
- **Frente de caixa:** se ficou um turno aberto, o caixa abre para fechar o turno, mas não vende.
- **Cashback:** o saldo que o cliente já tem continua podendo ser usado. Não se gera saldo novo. As vendas feitas nesse período não geram saldo, nem quando o módulo volta: o cashback vale para as vendas feitas depois que o sistema recebe a licença com o módulo de novo.

Desligar o cashback na própria configuração do sistema (aba **CashBack**) segue a mesma ideia: o sistema pede confirmação, mantém o saldo que os clientes já têm, e as vendas feitas com ele desligado não geram saldo, nem depois de ligar de novo.
