Depois que os revisores terminam as avaliações, o evento pode ter duas atividades opcionais antes da decisão: a **réplica** (rebuttal) e a **discussão**. Elas são independentes: você pode usar as duas, só uma, ou nenhuma.

Atividade | Quem participa | O que é
--------- | -------------- | -------
Réplica (rebuttal) | Autores | Um texto em que os autores reagem às revisões, defendendo o artigo. Exige que os autores possam ver as revisões.
Discussão | Revisores (e os chairs, que acompanham) | Mensagens trocadas pelos revisores de um artigo, para chegar a um consenso. Os autores nunca as veem.

Um fluxo típico é: os revisores terminam as revisões, os autores as leem e escrevem uma réplica, depois os revisores leem a réplica, discutem por mensagens e, se chegarem a uma nova opinião, atualizam suas revisões. A discussão também pode ser usada sozinha, para que os revisores conversem entre si sem réplica.

## Habilitando a réplica e a discussão

Abra _Revisões > Configuração_ (página "Configurações da revisão"). O **Checklist** tem as mesmas tarefas na **Fase de discussão**: _Datas de rebuttal_, _Datas do período de discussão_, _Permitir que o TPC visualize revisões_ e _Notificar revisores_.

1. Em **Contestações**, ligue **Habilitar e mostrar contestações** e defina quando o período de réplica começa e termina.
2. Em **Mensagens de discussão**, ligue **Habilitar mensagens de discussão** e defina quando o período de discussão começa e termina.
3. Em **Que revisões os autores podem visualizar?**, ligue **Autores podem ver revisões** (e, se quiser, **Autores podem ver notas das revisões**). Sem isso os autores não têm o que responder.
4. Em **Revisões vistas pelos revisores**, escolha **Todas**, para que cada revisor possa ler as revisões dos outros antes de discutir.
5. Clique em **Salvar alterações**.

![Períodos de réplica e discussão na configuração da revisão](images/manual/review-settings.png#themed "Configurações da revisão: as seções de réplica e de mensagens de discussão")

Em um evento de várias rodadas, réplica e discussão são definidas por rodada; as mensagens e réplicas das rodadas anteriores aparecem somente para leitura. Veja [Revisão em Várias Rodadas](Multi-Round-Review).

## O que cada pessoa vê

* Os **autores** escrevem a réplica na página da própria submissão, enquanto o período de réplica está aberto. Quando a enviam, o primeiro autor recebe um e-mail (modelo _Ao enviar rebuttal_). Eles nunca veem as mensagens de discussão.
* Os **revisores** e os **chairs** veem a réplica e trocam mensagens de discussão na página da submissão, enquanto o período de discussão está aberto. Cada nova mensagem é enviada por e-mail aos revisores do artigo e aos chairs (modelo _Ao enviar mensagem de discussão_). Os chairs podem excluir uma mensagem.
* **Quem escreveu cada mensagem.** As mensagens são escritas por revisores. Por padrão, um membro do TPC vê as mensagens dos outros revisores sem nome: elas aparecem como _Revisor #1_, _#2_ e assim por diante. Se você escolher **Mostrar o nome do revisor para > Todas** na configuração da revisão, os membros do TPC veem quem escreveu cada mensagem. Os chairs sempre veem os remetentes (exceto quando a identidade do revisor está oculta dos chairs por causa de um artigo de autoria de um chair, veja [Revisão de Artigos](Paper-Review)). Cada pessoa sempre vê as próprias mensagens como suas. Com apenas 2 revisores, é óbvio para cada um quem escreveu a outra mensagem.
* **Os revisores podem alterar suas revisões** nesse período se a discussão levar a um consenso (a não ser que a revisão esteja bloqueada após o prazo).

## Abrindo a discussão

Quando o período de discussão começa, os revisores **não são notificados automaticamente**: o chair precisa avisá-los de que podem discutir as revisões. Há duas formas:

1. Enviar um e-mail a todos os revisores em _E-mails > Enviar E-mail_. Escolha **Revisores** como destinatários (você pode restringir por trilha, grupo de submissão ou grupo de TPC) e avise que eles podem discutir as revisões se acharem necessário.
2. Enviar uma mensagem inicial de discussão nos artigos cujas revisões estão em conflito. Para encontrá-los, use o span: em _Submissões > Lista de submissões_, mostre a coluna **Span das notas** (menu de colunas, grupo _Revisões e notas_), ordene por ela e compare com os limites de _Detecção de conflitos da revisão_ na configuração da revisão.

Próxima fase: **[Fase de Seleção](Selection-Phase)**
