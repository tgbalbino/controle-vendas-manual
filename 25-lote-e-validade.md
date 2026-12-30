# Lote e validade

[Voltar ao índice](README.md)

## Ativar o controle

Em **Produtos**, abra o produto e entre na aba **Estoque**. Clique em **Controle de lotes do produto**. Confirme a ativação e informe os dias mínimos para vender e os dias de aviso. Deixe o aviso vazio para usar a configuração geral.

O saldo existente entra em **SALDO-INICIAL**, sem validade. Confira as prateleiras e faça uma contagem por lote para identificar a mercadoria. O histórico anterior à ativação não recebe lotes.

## Comprar e vender

Ao finalizar uma compra de produto controlado, informe número, validade e quantidade de cada lote. A soma deve ser igual à quantidade do item. O número do lote não diferencia maiúsculas de minúsculas, e o mesmo lote não pode aparecer em duas linhas do item. A fabricação é opcional. As datas podem ser digitadas ou escolhidas no calendário.

O alto da janela mostra o produto, a quantidade do item, o que já foi informado nos lotes e quanto falta ou sobra; cada linha nova já vem com o que falta e com a validade digitada no item da compra, que pode ser trocada. Os botões no alto são **+** (adicionar lote), lixeira (remover), ✓ (confirmar) e X (cancelar). Se você cancelar, a compra continua pendente: os lotes dos itens já confirmados ficam gravados e a janela volta na próxima finalização.

Se a nota XML trouxer lotes completos, eles são aproveitados na entrada. Revise os itens pendentes antes de finalizar.

Na venda, o sistema usa primeiro o lote que vence antes. Em **Administração > Configuração do sistema > Lotes**, o administrador pode exigir escolha manual ou permitir a troca. Ao adicionar um lote na janela da venda, a quantidade vem preenchida com o que falta no item, até o saldo daquele lote. Lotes bloqueados e abaixo do prazo mínimo ficam fora da seleção automática. Para vender vencidos, habilite a opção e solicite a senha e o motivo da liberação.

No PDV, digite ou leia o número do lote ao incluir o produto controlado. A quantidade precisa caber no saldo desse lote. Se o número existir com mais de uma validade, sai o que vence primeiro. Ao mudar a quantidade, informe o lote novamente. Uma venda em espera conserva o lote informado.

## Consultar e bloquear

No cadastro do produto, a aba **Estoque** mostra ao lado o **Saldo por lote**: número, fabricação, validade, quantidade e situação (Liberado, Bloqueado ou Vencido), do que vence primeiro para o que vence depois. Lotes sem saldo não aparecem. Abaixo fica a **Soma dos lotes**; ela deve ser igual à quantidade em estoque e, se não for, aparece em vermelho (nesse caso, rode a auditoria de estoque ou chame o suporte).

Em **Estoque > Lotes**, filtre por produto, situação e validade. Marque **Com saldo** para ver os lotes disponíveis no estoque. Use **Bloquear** ou **Liberar** e informe o motivo. A correção de validade exige administrador e motivo.

Selecione um lote e clique em **Rastrear** para consultar a origem e os movimentos. É possível salvar o texto ou imprimir. **Saldo**, **Movimentos** e **A vencer** abrem relatórios. O custo estimado usa o preço de compra do cadastro do produto.

## Contar por lote

Na contagem de estoque, carregue o saldo e selecione o produto. Clique em **Contar lotes do produto selecionado**. Informe a quantidade encontrada em cada lote, inclusive zero. Use **Lote encontrado** para registrar um lote ausente da lista. Confira se a soma corresponde à contagem do produto e finalize. Se o saldo de algum lote mudou desde a carga, recarregue antes de finalizar.

## Cancelamentos e devoluções

O cancelamento devolve o saldo ao lote de origem. Na devolução de venda, o sistema recupera os lotes da venda. Na devolução de compra, a saída usa os lotes da compra de origem e exige saldo suficiente.
