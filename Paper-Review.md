Esta página descreve como preparar e conduzir a revisão dos artigos: configurar a revisão, montar o formulário de revisão, formar o TPC, atribuir as revisões e acompanhar o andamento. Todas as páginas ficam na área do chair do evento, no grupo **Revisões** do menu lateral, salvo quando indicado.

> Seu evento tem mais de uma etapa de revisão (por exemplo, revisão por pares seguida de meta-review)? Veja **[Revisão em Várias Rodadas](Multi-Round-Review)**. Os passos abaixo descrevem o processo padrão de rodada única, que também é a rodada 1 de um evento de várias rodadas.

## Visão geral dos passos

Passo | Onde | O que você faz
----- | ---- | --------------
1\. Configurar a revisão | _Revisões > Configuração_ | Prazo, visibilidade, anonimato, bid, réplica, discussão, número de revisões, conflitos.
2\. Montar o formulário de revisão | _Revisões > Formulário de revisão_ | Perguntas, escalas e pesos.
3\. Ajustar os modelos de e-mail | _E-mails > Modelos de e-mail_ | Convites, lembretes e notificações da fase de revisão.
4\. Formar o TPC | _Revisões > Pessoas_ (ou _Evento > Pessoas_) | Adicionar ou convidar os membros do TPC.
5\. Bids | _Revisões > Configuração_ | Deixar que os membros do TPC indiquem quais artigos querem revisar.
6\. Atribuir as revisões | _Revisões > Sugerir atribuição_ | Gerar, ajustar e confirmar as atribuições.
7\. Notificar os revisores | _Revisões > Notificar revisores_ | Enviar convites, lembretes e avisos de atraso.
8\. Acompanhar o andamento | _Revisões > Status por submissão_ e _Status por revisor_ | Ver quem está atrasado e quem ainda precisa de revisores.

O **Checklist** (_Evento > Checklist_) tem essas tarefas na **Fase de revisão**.

## 1. Configurar a revisão

Abra _Revisões > Configuração_ (página "Configurações da revisão"). As opções são organizadas em seções. Clique em **Salvar alterações** quando terminar.

Seção | O que controla
----- | --------------
Configurações básicas | **Double blind**: os nomes dos autores não são visíveis para os revisores.
Limite para entrega de revisão | A **data limite padrão da revisão**. **Estender data de revisão para todas revisões** aplica uma nova data (posterior) a todas as revisões do evento; só as datas anteriores à nova são alteradas, e não há como desfazer. **Bloquear revisões após o deadline** impede que os revisores editem depois do prazo.
Que revisões os autores podem visualizar? | **Autores podem ver revisões** e **Autores podem ver notas das revisões**. Necessário se o evento tiver fase de réplica.
Revisões vistas pelos revisores | **Próprias**, **Próprias + Designadas** (as revisões que o membro atribuiu a outros) ou **Todas**.
Mostrar o nome do revisor para | **Próprias + Designadas** ou **Todas**: quem pode ver os nomes dos outros revisores de um artigo. Quando um chair está entre os autores de um artigo e um membro do TPC delega a revisão a outra pessoa, a identidade desse revisor fica oculta para os chairs.
Verificação de similaridade | Liga a verificação de similaridade com uma conta Docoloc. Veja [Informações Adicionais](TPC-Chair-Additional-Information).
Bid | **Habilitar período de bid**, com datas de início e fim, e **Membros do TPC podem dar bid em submissões com status 'PENDENTE'**. Veja [5. Bids](#5-bids).
Contestações (réplica) | **Habilitar e mostrar contestações**, com datas de início e fim. Veja [Fase de Réplica e Discussão](Rebuttal-and-Discussion-Phase).
Mensagens de discussão | **Habilitar mensagens de discussão**, com datas de início e fim.
Limites de alocação de revisão | O **número de revisões necessárias para cada submissão** e se os membros do TPC podem atribuir artigos a **revisores externos** (pessoas que não são do TPC).
Detecção de conflitos da revisão | O JEMS calcula o **span** de um artigo: a diferença entre a maior e a menor nota que ele recebeu. Um span grande indica discordância. Defina o **limite de span A** e o **limite de span B**: span menor que A significa concordância, entre A e B indica conflito e maior que B indica conflito sério.

![Página de configuração da revisão](images/manual/review-settings.png#themed "Configuração da revisão")

## 2. Montar o formulário de revisão

Abra _Revisões > Formulário de revisão_ e clique em **Editar** (a página mostra uma prévia do formulário). Você pode adicionar, alterar ou remover perguntas, ou importar as perguntas de outro evento. As perguntas têm um de três tipos: **checkbox**, **radio** (escolha única) ou **texto**. Cada pergunta tem um **rótulo curto**, usado como título de coluna nas tabelas.

![Pré-visualização do formulário de revisão](images/manual/review-form.png#themed "Formulário de revisão")
![Edição de uma pergunta do formulário de revisão](images/manual/review-form-editor.png#themed "Edição de uma pergunta do formulário de revisão")

Para perguntas checkbox e radio, você deve definir dois parâmetros: o **Peso** e o **Peso global**. A soma de todos os pesos deve ser 1 ou 0, e o mesmo vale para a soma de todos os pesos globais (caso contrário o JEMS não salva). Esses pesos são usados para calcular a média e a média global (ponderada) do artigo, que podem ser usadas para ranquear os artigos. Na Lista de submissões elas aparecem como **Avg.** e **WAvg.**; aqui a segunda é chamada GAvg. O cálculo é o seguinte:

* Média (Avg) = soma(media(i))/N, onde i: {1..N}, e N é o número de revisões do artigo
* Média Global (GAvg) = soma(media(i)\*peso(i))/soma(peso(i)), onde i: {1..N}, e N é o número de revisões do artigo

A média e o peso da i-ésima revisão são dados por:

* media(i) = soma(score(j)/max_score \* peso_pergunta(j) \* 10), onde j: {1..M}, e M é o número de perguntas com nota na revisão i
* peso(i) = soma(score(j)/max_score \* peso_global_pergunta(j)), onde j: {1..M}, e M é o número de perguntas com nota na revisão i

As variáveis peso_pergunta(j) e peso_global_pergunta(j) são definidas no formulário para cada pergunta.

**Exemplo.** Suponha que o formulário de revisão tenha 3 perguntas configuradas da seguinte forma:

Número | Pergunta | Notas | Peso | Peso Global
------ | -------- | ----- | ---- | -----------
1\. | ORIGINALIDADE | 1-5 | 0.5 | 0.0
2\. | RECOMENDAÇÃO | 1-5 | 0.5 | 0.0
3\. | CONFIANÇA | 1-5 | 0.0 | 1.0

E as revisões foram preenchidas assim:

Perguntas | 1 | 2 | 3
--------- | - | - | -
Revisor 1 | 4 | 4 | 3
Revisor 2 | 5 | 5 | 5
Revisor 3 | 5 | 5 | 5

A média e o peso de cada revisão são calculados assim:

* media(1) = (4/5 \* 0.5 + 4/5 \* 0.5 + 3/5 \* 0.0) \* 10 = 8
* media(2) = (5/5 \* 0.5 + 5/5 \* 0.5 + 5/5 \* 0.0) \* 10 = 10
* media(3) = (5/5 \* 0.5 + 5/5 \* 0.5 + 5/5 \* 0.0) \* 10 = 10
* peso(1) = (4/5 \* 0.0 + 4/5 \* 0.0 + 3/5 \* 1.0) = 0.6
* peso(2) = (5/5 \* 0.0 + 5/5 \* 0.0 + 5/5 \* 1.0) = 1.0
* peso(3) = (5/5 \* 0.0 + 5/5 \* 0.0 + 5/5 \* 1.0) = 1.0

Revisão | Média | Peso
------- | ----- | ----
1 | 8 | 0.6
2 | 10 | 1.0
3 | 10 | 1.0

Portanto,

* Avg = (8 + 10 + 10) / 3 = 9.33
* GAvg = (8 \* 0.6 + 10 \* 1.0 + 10 \* 1.0) / (0.6 + 1.0 + 1.0) = 9.53

No exemplo, o Revisor 1 deu a menor nota, mas essa revisão tem a menor influência na Média Global do artigo, porque a nota da pergunta 3 (Confiança) é menor do que a dos outros dois revisores.

Clique em **Salvar formulário** para salvar as alterações. Se já houver revisões preenchidas, excluir uma pergunta ou opção apaga as respostas correspondentes; o JEMS pede confirmação antes.

## 3. Ajustar os modelos de e-mail

Abra _E-mails > Modelos de e-mail_ e revise os modelos da fase de revisão. O Checklist os lista: convite de revisão (_Ao atribuir revisão ao revisor_), convites confirmados e declinados, revisão criada, concluída e alterada, lembrete (_Ao lembrar revisão_), revisão atrasada (_Ao atrasar revisão_), os e-mails de delegação, o convite de TPC (_Ao convidar membro do TPC_) e sua aceitação, e o e-mail que pede aos membros do TPC que deem bid. Veja [Submissão de Artigos](Paper-Submission) para saber como funciona o editor de modelos.

![Editor do modelo de e-mail do convite de revisão](images/manual/email-template-review-invitation.png#themed "Edição do modelo do convite de revisão")

## 4. Formar o TPC

Abra _Revisões > Pessoas_ (a mesma página de _Evento > Pessoas_). Ela tem estas abas: **Membros do TPC**, **Convidados para o TPC**, **Convites declinados**, **Coordenadores do TPC** e **Coordenadores de publicações**.

![Abas da página Pessoas](images/manual/people-tabs.png#themed "Abas da página Pessoas")

Há duas formas de trazer alguém para o TPC:

* **Adicionar diretamente**: use **Adicionar membros ao TPC** (_Adicionar membro ao TPC diretamente, sem envio de convite_). Busque usuários já registrados no JEMS ou crie um novo. Depois você pode usar **Enviar notificação** para avisá-los (_Ao adicionar membro do TPC_).
* **Convidar**: use **Adicionar à lista de convites** (aba **Convidados para o TPC**), defina a **data limite para aceitar o convite ao TPC**, selecione as pessoas e clique em **Enviar convite** (_Ao convidar membro do TPC_). A pessoa aceita ou declina pelo link do e-mail; os chairs também podem aceitar ou declinar em nome do convidado, e **Reenviar e-mail** envia de novo.

Outras ações úteis:

* **Importar membros de outro evento** (membros ou convidados).
* Na aba **Membros do TPC**, cada linha mostra o número de **bids**, os tópicos definidos (você pode editá-los pelo lápis) e o **grupo de TPC** do membro. Selecione várias linhas para **Atribuir a grupo**, **Enviar notificação**, **Remover** ou **Copiar**. Veja _Grupos de TPC_ em [Informações Adicionais](TPC-Chair-Additional-Information).
* **Baixar** exporta a lista de e-mails ou uma planilha Excel.
* Membros com conta ainda não ativada ficam marcados, com um botão para reenviar o e-mail de ativação.

![Aba Membros do TPC](images/manual/people-tpc-members.png#themed "Membros do TPC")
![Aba Convidados do TPC](images/manual/people-tpc-invitees.png#themed "Lista de convidados do TPC")

## 5. Bids

Um **bid** é um membro do TPC dizendo que quer revisar um artigo. Em _Revisões > Configuração > Bid_, ligue **Habilitar período de bid** e defina o início e o fim. Depois, peça aos membros que deem seus bids (o Checklist tem a tarefa _Enviar e-mail para os membros do comitê darem bid em submissões para revisão_, usando _E-mails > Enviar E-mail_). Os membros também definem seus tópicos de interesse e seus conflitos de interesse. Bids, tópicos e conflitos alimentam as sugestões de atribuição.

## 6. Atribuir as revisões

Abra _Revisões > Sugerir atribuição_. A página é um fluxo guiado em quatro passos:

1. **Escopo**: quantas submissões precisam de revisores, com filtros por trilha e por grupo de submissão.
2. **Revisores**: os membros do TPC que podem receber revisões, com carga de trabalho, bids e tópicos. Filtre por grupo de TPC.
3. **Estratégia**: escolha **Satisfação justa dos bids** (o padrão) ou **Maior afinidade primeiro**, e os fatores de afinidade em **Configurações avançadas**. Clique em **Gerar sugestões**.
4. **Revisar e atribuir**: confira os indicadores e, para cada submissão, troque os revisores sugeridos se quiser. Defina o **prazo de revisão** e clique em **Atribuir N revisões**.

Só submissões com status **Submetida** (e não retiradas) recebem sugestões. Submissões que já têm revisões suficientes não são tocadas, e as revisões já atribuídas aparecem travadas. Um link na página abre a **Página clássica**, com a matriz completa de sugestões. As regras usadas pelos algoritmos estão explicadas em [Informações Adicionais](TPC-Chair-Additional-Information). O processo também é descrito no capítulo [Revisão em Várias Rodadas](Multi-Round-Review), que mostra em detalhe as telas desse fluxo.

Um revisor também pode ser atribuído **um a um**, na seção **Revisões** da página da submissão. Esse é o único jeito de atribuir revisores que **não** são membros do TPC (quando revisores externos são permitidos).

![Atribuição guiada, passo 1: Escopo](images/manual/assign-guided-scope.png#themed "Sugestões de atribuição, passo 1: Escopo")
![Atribuição guiada, passo 2: Revisores](images/manual/assign-guided-reviewers.png#themed "Sugestões de atribuição, passo 2: Revisores")
![Atribuição guiada, passo 3: Estratégia](images/manual/assign-guided-strategy.png#themed "Sugestões de atribuição, passo 3: Estratégia")
![Atribuição guiada, passo 4: Revisar e atribuir](images/manual/assign-guided-review.png#themed "Sugestões de atribuição, passo 4: Revisar e atribuir")

## 7. Notificar os revisores

Depois que as revisões são atribuídas, os revisores precisam ser notificados. Abra _Revisões > Notificar revisores_. A página tem três abas, cada uma usando um modelo de e-mail:

Aba | Quem recebe | Modelo
--- | ----------- | ------
Envia convite de revisão | Revisores que foram atribuídos mas ainda não notificados. | _Ao atribuir revisão ao revisor_
Notifica revisões pendentes | Revisores com revisões incompletas dentro do prazo. | _Ao lembrar revisão_
Notifica revisões atrasadas | Revisores com revisões incompletas depois do prazo. | _Ao atrasar revisão_

Selecione os revisores e clique em **Notificar revisores**. Uma prévia ("Notificação exemplo") mostra o e-mail, com um link para editar os modelos. Revisores que receberam por delegação a revisão de um artigo escrito (ou coescrito) por um chair do TPC aparecem como "Revisor anônimo". Em um evento de várias rodadas, a página tem um seletor de rodada.

![Página Notificar revisores](images/manual/notify-reviewers.png#themed "Notificar revisores")

## 8. Acompanhar o andamento

* **Status por submissão** mostra, para cada artigo, quantas revisões ele tem, em que situação e quem as faz.
* **Status por revisor** mostra a carga e o progresso de cada revisor. Use para descobrir quem está atrasado.

![Relatório Status por submissão](images/manual/review-status-per-submission.png#themed "Status por submissão")

Quando as revisões terminarem, siga para a [Fase de Réplica e Discussão](Rebuttal-and-Discussion-Phase) (se o seu evento tiver uma) ou para a [Fase de Seleção](Selection-Phase).
