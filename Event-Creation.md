Todo evento no JEMS3 começa com uma **solicitação**. Um administrador do JEMS (superusuário) analisa o pedido e, depois de aprovado, o evento é criado e os chairs podem começar a configurá-lo.

## Solicitando um novo evento

1. No menu lateral, abra **Eventos que coordeno** e clique em **Solicitar novo evento**.
2. Na página **Solicitar criação de evento**, preencha as seções abaixo. Os campos marcados com asterisco (\*) são obrigatórios.
3. Clique em **Enviar solicitação**.

Seção | O que preencher
----- | ---------------
Identidade | Nome do evento, acrônimo, ano e o **Identificador da página do evento**: a parte final do endereço do evento no JEMS3.
Localização | Cidade, estado, país e fuso horário.
Datas | **Começar em**, **Terminar em** e **Tornar público em** (quando o evento passa a ser listado publicamente). Você também pode escolher um **Evento-pai**, se o novo evento fizer parte de um evento maior.
Processo de revisão | **Rodada única** (o processo de sempre) ou **Várias rodadas** (por exemplo, revisão por pares seguida de meta-review). Veja [Revisão em Várias Rodadas](Multi-Round-Review). É só um pedido: o administrador pode confirmar ou mudar.
Dataverse | Opcional. Peça para usar o Dataverse da SBC para depositar os artefatos dos artigos aceitos. É só um pedido: a administração decide ao aprovar o evento.
Coordenadores de TPC | As pessoas que serão chairs do evento. Busque usuários por nome, e-mail ou ID; você pode reordenar os chairs arrastando e soltando.

![Formulário de solicitação de criação de evento](images/manual/event-request-form.png#themed "Solicitar criação de evento")

Enquanto não for respondida, a sua solicitação fica em **Eventos Pendentes**, dentro de **Eventos que coordeno**. Você recebe um e-mail quando o pedido é aceito ou rejeitado.

## Aprovando uma solicitação (superusuário)

As solicitações ficam em _Admin > Requisições de eventos_. Ao abrir uma, o administrador vê um assistente de três passos:

1. **Evento**: confere (e, se for preciso, corrige) os dados, o processo de revisão e o pedido de Dataverse.
2. **Coordenadores de TPC**: confere a lista de chairs.
3. **Resumo**: confere tudo e clica em **Aceitar** (a pergunta é "Você quer aprovar/criar este evento?") ou **Declinar** a solicitação.

O administrador também pode criar um evento diretamente, sem solicitação. Depois de aprovado, só o superusuário pode mudar o processo de revisão do evento (veja _Evento > Informações > Funções extras_ mais abaixo).

## Depois da aprovação

O evento aparece em **Eventos que coordeno**. Abra-o e comece pelo **Checklist**; o próximo passo é a [Fase de Submissão de Artigos](Paper-Submission).

![Eventos que coordeno, com o cartão do evento e uma solicitação pendente](images/manual/events-chairing-list.png#themed "Eventos que coordeno")

## Informações do evento

Os dados do evento podem ser editados a qualquer momento em _Evento > Informações_ (página "Informações do evento"). A página tem estas seções:

Seção | Conteúdo
----- | --------
Identidade, Localização, Datas | Os mesmos dados da solicitação. **Tornar público em** define quando o evento passa a ser listado.
Evento privado | Um seletor (Sim/Não) na seção Datas. Um **evento privado** nunca é listado publicamente (não aparece na lista pública de eventos), mesmo depois da data de **Tornar público em**. Os eventos são sempre criados como públicos: só os chairs podem torná-lo privado, aqui.
Descrição | O texto exibido na página do evento.
Hierarquia | O **Evento-pai** e a lista de sub-eventos (é possível baixar a lista de sub-eventos).
Dataverse | Aparece apenas quando a administração liberou o Dataverse para o evento. Veja [Informações Adicionais](TPC-Chair-Additional-Information).
Auditoria | Quando o evento foi criado e atualizado pela última vez.
Funções extras | **Visível apenas para o superusuário.** Liga os uploads em lote (usuários/autores, submissões e atribuição de revisões) e seleciona o processo de revisão (**Uma rodada** ou **Múltiplas rodadas**).

As **Pré-visualizações dos cartões do evento**, no fim da página, mostram como o evento aparece na página de rosto do JEMS3 e no topo da página do evento. As trilhas exibidas no cartão são administradas em _Submissões > Trilhas_.

![Página de informações do evento](images/manual/event-information.png#themed "Informações do evento")

## O dashboard do evento

_Evento > Dashboard_ é a primeira página da área do chair. Ele mostra números (submissões, revisões, membros do TPC) e gráficos, como submissões por status, tópico e país, revisões por status e membros do comitê por número de revisões e por situação do convite.

* Clique em **Editar dashboards** para personalizá-lo: adicione gráficos pelo painel **Componentes para dashboards**, redimensione ou remova cada gráfico e crie, renomeie ou exclua dashboards (cada dashboard é uma aba). Clique em **Sair da edição** quando terminar.

![Dashboard do evento](images/manual/event-dashboard.png#themed "Dashboard do evento")
