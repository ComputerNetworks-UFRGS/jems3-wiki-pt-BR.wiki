Em um evento de **rodada única** (o padrão, e o jeito como o JEMS sempre funcionou), todos os revisores avaliam todas as submissões de uma vez e o chair decide ao final. Em um evento de **várias rodadas**, a revisão acontece em fases. Por exemplo:

Rodada | Quem revisa | O que acontece
------ | ----------- | --------------
1\. Revisão por pares | Membros do TPC | Todas as submissões são revisadas.
2\. Meta-review | Um grupo menor (por exemplo, "Area chairs") | Só as submissões que o chair **fez avançar** são consolidadas e recebem uma recomendação.

Cada rodada tem **o seu próprio**:

* nome (em inglês e, se quiser, em português);
* formulário de revisão (campos e escalas);
* grupo de revisores (e, se quiser, revisores externos ao TPC);
* prazo, número de revisões por submissão e regras de visibilidade;
* período de discussão e de réplica (rebuttal).

Eventos que **não** ligarem este modo continuam funcionando exatamente como antes: sem seletores de rodada, sem coluna "Rodada" e sem páginas novas.

**Termos usados nesta página**

Termo | Significado
----- | -----------
Rodada | Uma fase de revisão, com status _Rascunho_, _Aberta_ ou _Encerrada_.
Avançar | Decisão do chair de que uma submissão segue para a próxima rodada.
Não avança | Decisão de que a submissão para naquela rodada.
R1, R2... | Selo com o número de ordem da rodada, usado nas tabelas.
Média das médias | A média geral de uma submissão em várias rodadas: a média das médias de cada rodada.

## Quem pode fazer o quê

Ação | Chair | Superusuário | Membro do TPC / revisor | Autor
---- | :---: | :----------: | :---------------------: | :---:
Pedir um evento (escolhendo o processo de revisão) | sim | sim | sim | sim
Aprovar o pedido e confirmar/mudar o processo de revisão | | sim | |
Ligar ou desligar várias rodadas num evento existente | | sim | |
Criar, configurar, abrir, encerrar e reabrir rodadas | sim | sim | |
Decidir quem avança | sim | sim | |
Enviar o resultado de uma rodada aos autores | sim | sim | |
Revisar na rodada em que foi designado | | | sim |
Ver as revisões da rodada liberada pelo chair | | | | sim

O superusuário tem **todas as permissões de chair** em todos os eventos.

## Ligando o modo de várias rodadas

### Ao pedir o evento

Em **Solicitar criação de evento**, a seção **Processo de revisão** oferece duas opções: **Rodada única** e **Várias rodadas**.

![Página de solicitação de evento, com a seção Processo de revisão e a opção Várias rodadas escolhida](images/multi-round/01-request-event.png#themed "Solicitação de evento: escolhendo Várias rodadas")

O pedido é apenas uma intenção: o superusuário que aprova pode confirmar ou mudar a escolha.

### Aprovando o pedido (superusuário)

Os pedidos ficam em **Requisições de eventos**. Cada cartão mostra o processo de revisão pedido.

![Lista de requisições de eventos, com o cartão da solicitação e a linha Processo de revisão: Várias rodadas](images/multi-round/02-event-requests.png#themed "Requisições de eventos pendentes")

Ao abrir um pedido, o assistente tem três etapas: **Evento**, **Coordenadores de TPC** e **Resumo**. Na primeira, a seção **Processo de revisão** vem preenchida com o pedido e pode ser trocada.

![Assistente de aprovação, etapa Evento, com a seção Processo de revisão](images/multi-round/03-approve-event.png#themed "Aprovação, etapa Evento")

Na etapa **Resumo**, confira os dados (inclusive a linha **Processo de revisão**) e clique em **Aceitar**. Depois de uma confirmação final, o evento é criado no modo escolhido, já com a **rodada 1**.

![Assistente de aprovação, etapa Resumo](images/multi-round/03b-approve-summary.png#themed "Aprovação, etapa Resumo")

![Diálogo de confirmação final da aprovação](images/multi-round/03c-approve-confirm.png#themed "Aprovação: confirmação final")

### Em um evento que já existe

Somente o **superusuário** vê este controle, em **Configurações do evento > Funções extras**:

![Seção Funções extras com o seletor Processo de revisão](images/multi-round/08-extra-features-review-process.png#themed "Funções extras: Processo de revisão")

* **Uma rodada**: o modo tradicional.
* **Múltiplas rodadas**: o coordenador passa a ter a página **Rodadas de revisão**.

Todo evento, mesmo antigo, já tem a **rodada 1**, com as revisões, o formulário e as regras que tinha antes. Ligar o modo não apaga nem move nada.

## A página Rodadas de revisão

Vá em _Revisões > Rodadas_. É o painel de controle do processo.

Um evento novo tem só a rodada 1, aberta, e o botão **Adicionar rodada**:

![Página Rodadas de revisão de um evento novo, com só a rodada 1](images/multi-round/04b-rounds-new-event.png#themed "Um evento novo: só a rodada 1")

Com duas rodadas, a linha do tempo mostra o status e o número de revisões de cada uma:

![Página Rodadas de revisão com a rodada 2 aberta](images/multi-round/05-rounds-round2-open.png#themed "Rodadas de revisão, com a rodada 2 aberta")

**A linha do tempo.** No topo, cada rodada é um cartão com o selo, o nome, o status (_Rascunho_, _Aberta_ ou _Encerrada_) e o total de revisões. Clique em um cartão para trabalhar nessa rodada. **Adicionar rodada** cria a seguinte.

**Os sete passos.** Cada rodada tem um painel com sete passos. Cada um mostra o seu estado (concluído ou pendente) e um atalho:

Passo | O que mostra | Atalho
----- | ------------ | ------
1\. Formulário | Se a rodada usa um formulário próprio ou ainda o da rodada 1. | _Ver formulário_
2\. Quem revisa | Os grupos do TPC que revisam (ou "Todo o TPC"). | _Escolher grupos_
3\. Prazos e regras | O prazo das revisões. | _Configurar rodada_
4\. Atribuir revisores | Quantas submissões já têm as revisões necessárias. | _Sugerir e atribuir_
5\. Andamento | Se a rodada está aberta e quantas revisões estão concluídas. | _Status por submissão_
6\. Avançar submissões | Escolher quais submissões seguem para a rodada seguinte. Na última rodada, a decisão final segue em "Notificar autores". | _Escolher submissões_
7\. Resultado da rodada (opcional) | Enviar aos autores as revisões concluídas da rodada. | _Enviar resultado_ e _Notificar autores_

![Passo 4, Atribuir revisores, mostra quantas submissões já têm as revisões necessárias](images/multi-round/37-rounds-step-assign.png#themed "Passo 4: Atribuir revisores")

![Rodada 1 encerrada, com os seus passos](images/multi-round/04-rounds-round1-closed.png#themed "Uma rodada encerrada")

Abaixo dos passos, defina o **nome** da rodada (o inglês é obrigatório; o português é opcional) e **quem revisa nesta rodada**: escolha os _grupos do TPC_ que podem receber revisões. Sem nenhum grupo, vale **todo o TPC**. O chip **Externos ao TPC** libera também quem não tem papel de comitê nem de chair no evento (por exemplo, um convidado para a meta-revisão).

## Criando a rodada seguinte

Clique em **Nova rodada**. O assistente tem dois passos: **Ponto de partida** e **Confirmar**.

![Diálogo Nova rodada, com as opções Rodada em branco e o modelo Revisão por pares para Meta-review](images/multi-round/06-new-round-dialog.png#themed "Nova rodada: ponto de partida")

Opção | O que faz
----- | ---------
Rodada em branco | Cria uma nova etapa depois da última, com a mesma configuração dela. Você ajusta formulário, revisores e prazos em seguida.
Revisão por pares → Meta-review (modelo) | Cria a segunda fase já preparada: formulário de **parecer consolidado e recomendação** (aceitar, aceitar com ressalvas, rejeitar); **uma revisão por submissão**; revisores vendo os pareceres e as notas da rodada anterior; discussão habilitada; revisões atrasadas bloqueadas. Depois de criar, escolha o grupo que faz a meta-review (por exemplo, _Area chairs_). Tudo continua editável.

O modelo só está disponível enquanto o evento tem **uma única rodada**. Com duas ou mais, use "Rodada em branco".

![Passo Confirmar do modelo, com a lista do que a meta-review já vem preparada](images/multi-round/06b-new-round-template.png#themed "Nova rodada: confirmando o modelo")

A nova rodada nasce como **Rascunho**: não recebe atribuições nem revisões até ser aberta.

**As datas não são copiadas.** A nova rodada copia as configurações da anterior, mas não as datas (prazo de revisão, lembretes, bid, discussão e réplica), porque elas já passaram. O passo 3 pede _Defina o prazo das revisões_; defina as datas antes de abrir a rodada.

## Configurando uma rodada

Em **Configurar rodada** (passo 3), abre-se a página **Configurações da revisão**, com o seletor **Configurando** no alto (uma aba por rodada) e o link **Gerenciar rodadas**.

![Página Configurações da revisão para a rodada Meta-review](images/multi-round/07-round-settings.png#themed "Configurações da revisão de uma rodada")

A página tem dois blocos: **Configurações de "rodada"** (etiqueta _Desta rodada_) valem só para a rodada escolhida, e **Configurações do evento** (etiqueta _Do evento_) valem para todas as rodadas (por exemplo, _double blind_ e quem vê o nome do revisor).

Seção | Para que serve
----- | --------------
Limite para entrega de revisão | O prazo da rodada. _Estender o prazo para todas as revisões desta rodada_ aplica a nova data a todas. Uma caixa permite entregas atrasadas, após o prazo e após o encerramento da rodada.
Limites de alocação de revisão | Quantas revisões cada submissão precisa e se o TPC pode atribuir a revisores externos.
Que revisões os autores podem visualizar? | Se os autores veem as revisões e as notas desta rodada.
Revisões vistas pelos revisores | _Próprias_, _Próprias + Designadas_ ou _Todas_.
Rodadas anteriores | Se os revisores desta rodada veem as revisões e a discussão das rodadas anteriores, se incluem notas e estatísticas delas, e se quem já revisou a submissão pode revisá-la de novo.
Bid, Contestações (rebuttal), Mensagens de discussão | O período de cada atividade, por rodada.
Detecção de conflitos da revisão | Limites de _span_ A e B (diferença entre notas) usados para destacar divergências.

O **formulário de revisão** de cada rodada é editado pelo passo 1 (_Ver formulário_). Uma rodada nova usa o formulário da rodada 1 até você criar um próprio.

## Atribuindo revisores a uma rodada

Há dois caminhos: **várias de uma vez**, pela atribuição guiada, ou **uma a uma**, na página da submissão.

### Atribuição guiada

Vá em _Revisões > Sugestão de atribuição_, ou use o passo **4. Atribuir revisores** da página de rodadas (que abre o fluxo já nessa rodada). Só uma rodada aberta recebe atribuições. A página guia o chair em quatro passos.

![Atribuição guiada, passo 1: submissões da rodada, quantas precisam de revisores, cobertura por trilha](images/multi-round/32-assign-scope.png#themed "Atribuição guiada, passo 1: Escopo")

**Passo 1, Escopo.** Quantas submissões estão na rodada (na rodada 2, as que avançaram), quantas ainda precisam de revisores, vagas em aberto, já cobertas e retiradas (que nunca recebem revisores), com cobertura e filtros por trilha e por grupo de submissão.

![Atribuição guiada, passo 2: revisores da rodada com carga, bids e tópicos](images/multi-round/33-assign-reviewers.png#themed "Atribuição guiada, passo 2: Revisores")

**Passo 2, Revisores.** Os membros dos grupos da rodada (ou todo o TPC), com a carga nesta rodada e no total, bids, tópicos e se revisaram a submissão na rodada anterior. Inclua ou exclua membros, filtre por grupo do TPC e escolha a política para **quem revisou a submissão na rodada anterior**: neutro (padrão), preferir (continuidade) ou evitar (olhar novo).

![Atribuição guiada, passo 3: cartões de algoritmo e sinais usados](images/multi-round/34-assign-strategy.png#themed "Atribuição guiada, passo 3: Estratégia")

**Passo 3, Estratégia.** _Satisfação justa dos bids_ (padrão) ou _Maior afinidade primeiro_, os sinais usados (bids, afinidade de tópicos, rodada anterior, carga equilibrada) e, em _Configurações avançadas_, os fatores de afinidade. **Gerar sugestões** calcula em uma fração de segundo.

![Atribuição guiada, passo 4: indicadores, lista por submissão com revisores editáveis e a barra de ações](images/multi-round/35-assign-review.png#themed "Atribuição guiada, passo 4: Revisar e atribuir")

**Passo 4, Revisar e atribuir.** Indicadores (revisões novas, cobertura, vagas em aberto, revisões por revisor, satisfação dos bids) e três visões:

* **Por submissão:** chips travados para as revisões já atribuídas e um chip por vaga nova. Clique no nome para escolher outro revisor ou deixar a vaga em aberto. Opções: mostrar autores, revisores lado a lado ou um abaixo do outro, busca e **Excel**.
* **Por revisor:** o que cada revisor recebe e a barra de carga.
* **Matriz de afinidade:** desenhada só quando aberta.

![Matriz de afinidade com os nomes dos revisores a 45 graus e destaque de linha e coluna](images/multi-round/36-assign-matrix.png#themed "Matriz de afinidade")

A atribuição guiada só coloca **membros do TPC** (dos grupos da rodada). Revisores **externos ao TPC** são atribuídos um a um, na página da submissão (próxima seção).

Defina o **prazo de revisão** na barra flutuante e clique em **Atribuir N revisões**. Depois, use **Enviar convites** para avisar os revisores da rodada. Voltar depois é seguro: as revisões atribuídas aparecem travadas e contam na carga de cada revisor, e as novas sugestões só preenchem as vagas que faltam.

### Uma a uma, na página da submissão

A atribuição na **página da submissão** (seção _Revisões_) continua como sempre. O que muda é que o sistema **diz em qual rodada** a revisão vai entrar.

![Página da submissão com a faixa As revisões atribuídas aqui entram em: Meta-review](images/multi-round/30-submission-chair-view.png#themed "Submissão, visão do chair")

O bloco de revisões tem uma aba por rodada, as notas gerais, as médias de cada rodada e, abaixo, a faixa **"As revisões atribuídas aqui entram em: Meta-review"** com os revisores aceitos e o botão **Configurar rodada**.

![Diálogo Membros do comitê de programa com a faixa da rodada de destino](images/multi-round/31-assign-committee-members.png#themed "Atribuindo: membros do comitê")

**Quem pode ser atribuído**

* Com **grupos** definidos para a rodada, só membros desses grupos. Membros do TPC fora dos grupos são **recusados**.
* **Externos ao TPC** só entram se o chip **Externos ao TPC** estiver ligado na rodada.
* Uma rodada **sem grupos** aceita todo o TPC.
* A atribuição só vale para submissões que **participam da rodada** (na rodada 2, as que avançaram).

## Abrindo e encerrando rodadas

No painel da rodada, o botão do canto superior muda conforme o estado:

Estado | Botão | Efeito
------ | ----- | ------
Rascunho | Abrir rodada | Passa a receber atribuições e revisões; os lembretes de prazo começam a valer.
Aberta | Encerrar rodada | Os revisores deixam de enviar e editar revisões (a menos que a rodada aceite atrasadas); os lembretes param.
Encerrada | Reabrir rodada | A rodada volta a receber atribuições e revisões. Não é possível depois que a rodada seguinte começou.

Regras que o sistema aplica:

* Só **uma rodada fica aberta** por vez. Se outra estiver aberta, o sistema avisa: _"Outra rodada está aberta. Encerre-a primeiro."_
* Para abrir uma rodada, **a anterior precisa estar encerrada**.
* Uma rodada que **já tem revisões ou decisões** não pode ser excluída.

## Decidindo quem avança

Quando a rodada termina (ou quando você já tem o que precisa), decida quais submissões seguem. Há dois caminhos, com o mesmo diálogo: o passo **6. Avançar submissões** da página de rodadas, ou a **lista de submissões (ranking)**: marque as linhas e clique em **Decidir avanço**.

![Lista de submissões com duas linhas selecionadas e a barra de ações](images/multi-round/14-ranking-selection.png#themed "Selecionando submissões no ranking")

![Diálogo para avançar de Revisão por pares para Meta-review](images/multi-round/15-advance-dialog.png#themed "Diálogo de avanço")

* O título diz **de qual rodada para qual**.
* Filtre por situação: **Todas**, **Em avaliação**, **Avançaram**, **Não avançaram**. O resumo mostra as contagens.
* A tabela mostra, para cada submissão, as **revisões concluídas** (por exemplo, 2/2), **Avg.**, **Span** e a **situação** atual.
* Use **Selecionar todas as visíveis** ou marque linha a linha.
* A **Nota da decisão** (opcional) fica registrada junto, por exemplo: _média acima de 3,5 na revisão por pares_.
* **Avançar para "Meta-review"** leva as selecionadas para a rodada seguinte; **Não avança** registra que param ali.

**Pontos importantes**

* Você pode decidir **por partes** e **mudar de ideia**: uma decisão pode ser desfeita enquanto **nada tiver sido feito na rodada seguinte** (nenhuma revisão atribuída lá).
* Na **última rodada** não há para onde avançar: a decisão final segue em **Notificar autores**.
* Submissões que **não participam** da rodada de origem são ignoradas (o diálogo avisa quantas).
* **Submissões retiradas não avançam.** Elas aparecem com o selo _Retirada_, não podem ser selecionadas e não contam como _Em avaliação_.
* A coluna **Rodada** do ranking mostra _R2 · Em avaliação_, _R1 · Não avançou_ etc.

## A lista de submissões (ranking) por rodada

Vá em _Submissões > Lista de submissões_. Em um evento de várias rodadas, a tabela ganha:

![Ranking com a coluna Rodada, uma tabela de notas por rodada e colunas de média por rodada](images/multi-round/10-ranking-by-round.png#themed "Ranking em um evento de várias rodadas")

* Coluna **Rodada**: em qual rodada a submissão está e a decisão.
* Em **Notas individuais**: **uma tabela por rodada**, com o selo, o nome da rodada, os revisores, as notas de cada campo, **Avg.** e **Peso**, e uma linha de **Avg.** no rodapé.
* Colunas de **Avg.**, **WAvg.** (média ponderada) e **Span** **por rodada** (selos R1, R2...), mais as colunas **gerais** (média das médias de cada rodada).

O botão de colunas abre o menu com os grupos _Submissão_, _Autores_, _Evento_, _Revisões e notas_ e _Outros_.

![Menu de colunas do ranking](images/multi-round/11-ranking-columns-menu.png#themed "Menu de colunas")

O item **Notas por rodada…** abre um diálogo em que cada rodada tem o seu cartão, com duas escolhas independentes: **Colunas na tabela** (quais médias aparecem como coluna daquela rodada) e **Campos no detalhamento** (quais campos do formulário aparecem na tabela de notas individuais).

![Diálogo Notas por rodada](images/multi-round/12-ranking-scores-per-round-dialog.png#themed "Notas por rodada")

Isto muda **só o que é exibido**: as médias e o span continuam usando **todos os campos** do formulário. A escolha é **salva por evento**.

**Rodada** também é um filtro de múltipla escolha, como o de status. Escolher uma rodada mostra as submissões que **participam** dela (a rodada 1 inclui todas; as demais, as que avançaram).

![Filtros do ranking, com Rodada](images/multi-round/13-ranking-filters.png#themed "Filtros")

**Como as médias são calculadas**

* As colunas **por rodada** usam só as revisões **daquela rodada**.
* As colunas **gerais** são a **média das médias** de cada rodada em que a submissão tem revisões.
* Em um evento de rodada única nada muda.

### Exportando

No ranking, o menu **três pontos** tem **Baixar como página HTML** e **Baixar como planilha Excel**; a barra de seleção tem **Copiar**. As exportações **espelham o que está na tela**: HTML e Copiar trazem uma tabela por rodada; o Excel tem formato **longo** (uma linha por revisão), com um bloco por rodada que usa **todos os campos** do formulário daquela rodada e fórmulas de média no rodapé de cada bloco.

![Menu de três pontos do ranking](images/multi-round/17-ranking-export-menu.png#themed "Menu de exportação")

## Relatórios e lembretes

Os relatórios de **Revisões** e **Notificar revisores** têm um **seletor de rodada** no alto. Por padrão abrem na **rodada ativa**; escolha outra rodada ou **Todas as rodadas**. A escolha vai na URL (`?round=`).

**Status por submissão** mostra quantas revisões cada submissão tem, em que pé estão e quem as faz: indicadores (precisam de revisores, revisão completa, concluídas, atrasadas), uma barra por situação e uma tabela com uma bolinha por revisão exigida (cheia = concluída, anel = em andamento, tracejada = ainda sem revisor) e os revisores em chips. Nas submissões que ainda precisam de revisores, o ícone **pessoa +** abre a atribuição guiada na mesma rodada.

![Relatório Status por submissão](images/multi-round/20-report-status-by-submission.png#themed "Status por submissão")

**Status por revisor** mostra a carga, o andamento e o ritmo de cada revisor, com filtros e **Copiar e-mails** (por exemplo, só os atrasados).

![Relatório Status por revisor](images/multi-round/21-report-status-by-reviewer.png#themed "Status por revisor")

**Notificar revisores** tem três abas (convite, revisões pendentes, revisões atrasadas) que enviam **só para a rodada escolhida**. Os lembretes automáticos seguem o prazo e o intervalo de cada rodada.

![Página Notificar revisores com o seletor de rodada](images/multi-round/22-notify-reviewers.png#themed "Notificar revisores")

## Comunicando os autores

Há **dois avisos diferentes**. Não os confunda.

### Resultado da rodada (opcional)

Envia aos autores **as revisões concluídas daquela rodada**. Use quando quiser dar um retorno parcial (por exemplo, depois da revisão por pares) **sem** comunicar a decisão final. Abra pelo passo 7 da página de rodadas (**Enviar resultado**), ou por **Notificar resultado** na barra de ações do ranking (depois de marcar as submissões).

![Diálogo Notificar resultado com seletor de rodada, lista de submissões e prévia do e-mail](images/multi-round/16-notify-round-result-dialog.png#themed "Notificar resultado")

* Escolha a **rodada** no alto.
* Só entram as submissões **com ao menos uma revisão concluída** na rodada; as demais ficam desabilitadas.
* A **prévia do e-mail** é a formatada de verdade, para a submissão em foco.
* **Liberar também as notas aos autores**: sem marcar, os autores veem **só os textos** das revisões; marcando, veem também as **notas**.
* Enviar **libera a rodada aos autores**. **Atenção:** as revisões da rodada ficam visíveis aos autores de **todas** as submissões dela, não só das selecionadas.

O e-mail usa o modelo **"Ao notificar o resultado da rodada"**, editável em **E-mails > Modelos de e-mail**.

![Editor do modelo de e-mail do resultado da rodada](images/multi-round/23-email-template-round-result.png#themed "Modelo de e-mail: resultado da rodada")

Variáveis deste modelo: `{{round_name}}` (nome da rodada, em português quando houver), `{{round_name_en}}`, `{{round_deadline}}`, `{{round_deadline_PT_BR}}` e `{{all_reviews}}` (as revisões concluídas da rodada), além das comuns (`{{user_full_name}}`, `{{submission_title}}`, `{{event_name}}`, `{{link_submission_page}}` etc.).

### Notificar autores (decisão final)

É o aviso do **final do processo**, em _Submissões > Notificar autores_. O resultado da rodada **nunca o substitui**.

### O que o autor vê

O autor só vê as revisões de uma rodada **depois que ela é liberada** (pelo resultado da rodada ou pela configuração _Autores podem ver revisões_). Quando liberada, a página da submissão mostra, por rodada, o nome, quantas revisões foram concluídas, o status e as médias (se as notas foram liberadas). Os revisores aparecem anônimos (_Revisor #1_, _#2_).

![Página da submissão vista pelo autor](images/multi-round/40-author-view.png#themed "Visão do autor")

## Roteiro sugerido para um evento de duas fases

**Antes de abrir**

1. Peça o evento com **Várias rodadas** (ou peça ao superusuário que ligue em _Funções extras_).
2. Em **Rodadas de revisão**, confira o nome da rodada 1 (por exemplo, _Revisão por pares_).
3. Monte o **formulário** da rodada 1 e defina **grupos** (ou todo o TPC) e **prazo**.
4. Em **Grupos do TPC**, crie o grupo da meta-revisão (por exemplo, _Area chairs_).

**Rodada 1**

5. **Abra** a rodada, atribua os revisores e use **Notificar revisores** para enviar os convites.
6. Acompanhe em **Status por submissão** e **Status por revisor**; envie os lembretes.
7. Ao fim do prazo, **encerre** a rodada.
8. No **ranking**, ordene por média, filtre, discuta e **Decida o avanço**, anotando o critério.
9. (Opcional) Envie o **Resultado da rodada** aos autores.

**Rodada 2**

10. **Nova rodada > Revisão por pares > Meta-review**; ajuste o grupo (ligue **Externos ao TPC** se precisar) e o prazo.
11. **Abra** a rodada 2 e atribua os revisores às submissões que avançaram.
12. Acompanhe e **encerre** a rodada 2.
13. No ranking, confira as notas **por rodada** e as **gerais**; use as exportações para a reunião do TPC.

**Fechamento**

14. Registre as **decisões finais** (status das submissões) e use **Notificar autores**.

## Perguntas frequentes

**Não vejo a página "Rodadas de revisão".** O evento está em rodada única. Peça ao superusuário para ligar _Múltiplas rodadas_ em _Configurações do evento > Funções extras_.

**Não consigo abrir a rodada 2.** A rodada 1 precisa estar **encerrada** e nenhuma outra pode estar aberta.

**Escolhi "Avançar" por engano.** Reabra o diálogo e marque **Não avança** para as mesmas submissões. Só funciona **enquanto não houver revisões atribuídas na rodada seguinte**.

**Não consigo atribuir um revisor.** Confira os **grupos** da rodada: quem não pertence a eles é recusado. Para convidados de fora do TPC, ligue **Externos ao TPC**. A submissão também precisa ter **avançado** para a rodada.

**Não consigo excluir uma rodada.** Rodadas com revisões ou decisões não podem ser excluídas.

**O modelo "Revisão por pares → Meta-review" está desabilitado.** Ele só existe enquanto o evento tem **uma única** rodada. Use "Rodada em branco".

**A tabela de notas mostra poucas colunas.** Abra **Notas por rodada** e use **Mostrar todos**. A visão é salva por evento.

**O autor não vê as revisões.** Envie o **Resultado da rodada** (ou ative _Autores podem ver revisões_ na rodada). Para ver as notas, marque **Liberar também as notas aos autores**.

**O evento tem apenas uma rodada. Preciso me preocupar?** Não. O comportamento é o de sempre, sem seletores nem colunas novas.
