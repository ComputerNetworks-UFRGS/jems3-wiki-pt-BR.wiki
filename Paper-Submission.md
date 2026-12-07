Antes que os autores possam submeter, os chairs precisam fazer a configuração básica do evento: tópicos, trilhas (com datas e arquivos), modelos de e-mail e, opcionalmente, um formulário de submissão. Tudo é feito na área do chair do evento (abra o evento em **Eventos que coordeno**). A página **Checklist** (_Evento > Checklist_) lista essas tarefas na **Fase de submissão**.

## Passo a passo

1. [Defina os tópicos](#1-defina-os-topicos): _Evento > Tópicos_.
2. [Crie as trilhas](#2-crie-as-trilhas-e-seus-arquivos): _Submissões > Trilhas_.
3. [Ajuste os modelos de e-mail](#3-ajuste-os-modelos-de-e-mail): _E-mails > Modelos de e-mail_.
4. [Crie o formulário de submissão](#4-crie-o-formulario-de-submissao-opcional) (opcional): _Submissões > Form. submissão_.
5. Use os [controles de publicação](#registro-de-autor-copyright-e-apresentacao) se o evento precisar: _Publicação > Controles de publicação_.

## 1. Defina os tópicos

Abra _Evento > Tópicos_ (página "Tópicos do evento").

* **Novo tópico** cria um tópico principal e **Novo sub-tópico** cria um tópico dentro dele. Você pode adicionar vários tópicos de uma vez, separados por `;`. Use **Reordenar** para mudar a ordem.
* **Copiar tópicos de outro evento** (ou **Importar de outro evento**, quando a lista está vazia) herda os tópicos de um evento anterior: escolha o evento, marque os tópicos (**Marcar todos** ajuda) e clique em **Adicionar tópicos para o evento**.
* **Exigir entre ... e ...** define o mínimo e o máximo de tópicos que cada submissão deve ter (0 no máximo significa sem limite).
* Clique em **Salvar tópicos** para salvar.

Os membros do TPC (revisores) podem selecionar seus tópicos de interesse. Os tópicos de interesse determinam em quais artigos o revisor pode manifestar interesse (bid) e alimentam o [algoritmo de sugestão de atribuição](TPC-Chair-Additional-Information).

![Página de tópicos do evento](images/manual/event-topics.png#themed "Tópicos do evento")

## 2. Crie as trilhas e seus arquivos

Uma **trilha** agrupa os artigos de um evento segundo algum critério. Um evento pode ter várias trilhas: por exemplo, uma trilha principal, uma de pôsteres, uma de demonstrações ou uma de workshops. Abra _Submissões > Trilhas_ e clique em **Adicionar** (ou no lápis, para editar uma trilha). Cada trilha tem as partes abaixo.

**Registro**

Campo | O que faz
----- | ---------
Título da trilha | O nome da trilha.
Tornar público em | Quando a trilha fica visível para os autores (aparece como "Visível a partir de" na lista de trilhas).
Data limite de registro | O limite para registrar submissões. Depois dela, os autores ainda podem editar as informações da submissão (não os arquivos) apenas se o status dela for um dos marcados em **Edição de submissões**.

**Edição e retirada de submissões.** Em _Edição de submissões_, você escolhe em quais status (_Rascunho_, _Submetida_, _Aceita_, _Rejeitada_) os autores ainda podem editar as informações da submissão depois da data limite de registro. Em _Remoção de submissões_, você escolhe em quais status os autores podem retirar uma submissão e se podem retirá-la enquanto ela está em revisão (status Rascunho ou Submetida).

**Arquivos de Submissão.** Cada trilha tem um ou mais **arquivos de trilha**: os arquivos que os autores devem enviar (por exemplo, o artigo para revisão e, depois, a versão final camera-ready). Clique em **Adicionar arquivo de trilha** e defina:

Campo | O que faz
----- | ---------
Nome do arquivo, Descrição | O que o autor vê ao enviar.
Formatos dos arquivos | Formatos permitidos (PDF, DOC, HTML, entre outros).
URL do template | Um link para o modelo que os autores devem seguir.
Número máximo de páginas | 0 significa sem limite. Para formatos com páginas, também é possível permitir que o arquivo exceda o limite.
Tamanho máximo do arquivo | Em MB; 0 significa sem limite.
Tornar público em | Quando o arquivo fica visível para os autores.
Data limite de envio | O prazo para enviar este arquivo.
Envio obrigatório | Se o autor é obrigado a enviá-lo.
Visível para | Revisor e/ou Coordenador de Sessão.
Uso do modelo experimental da SBC | Marca o arquivo como obrigatoriamente no modelo da SBC.

Você pode adicionar quantos arquivos de trilha quiser (por exemplo, um para a submissão regular e outro para a versão camera-ready) ou excluí-los com **Excluir arquivo de trilha**. Clique em **Salvar** para salvar a trilha e seus arquivos. O JEMS também confere o prazo, o tamanho e o tipo do arquivo no servidor, quando o autor envia.

Se o evento estiver conectado ao Dataverse, a trilha também tem uma **Subcoleção do Dataverse** e cada arquivo de trilha uma opção **Integrar**; veja [Informações Adicionais](TPC-Chair-Additional-Information).

![Lista de trilhas do evento](images/manual/tracks-list.png#themed "Trilhas do evento")
![Configuração da trilha: datas de registro, regras de submissão e arquivos de trilha](images/manual/track-settings.png#themed "Configuração e arquivos da trilha")

## 3. Ajuste os modelos de e-mail

Abra _E-mails > Modelos de e-mail_. A página lista todos os modelos do evento (por exemplo, _Ao criar submissão_, _Ao alterar submissão_, _Ao retirar submissão_, _Ao faltar manuscrito_ e _Ao ocorrer problema no envio_ nesta fase). Clique em um modelo para abrir o editor.

* O modelo já vem com um texto padrão. Edite o **Assunto** e a **Mensagem**; digite `{{` para abrir a lista de campos disponíveis e use a prévia para ver o e-mail final.
* Em **Enviar cópia para** você pode incluir usuários na lista de cópia. Os chairs do evento são incluídos automaticamente.
* **Importar modelos** copia modelos de outro evento.

O Checklist sugere revisar ao menos _E-mail upload da submissão_, _E-mail retirada da submissão_ e _E-mail mudança na submissão_.

![Lista de modelos de e-mail](images/manual/email-templates.png#themed "Modelos de e-mail")
![Editor de modelo de e-mail](images/manual/email-template-editor.png#themed "Editor de modelo (Ao criar submissão)")

## 4. Crie o formulário de submissão (opcional)

Abra _Submissões > Form. submissão_ para coletar informações adicionais sobre cada submissão. O formulário pode ser importado de outro evento ou criado do zero. As perguntas podem ser de três tipos: **checkbox**, **radio** ou **texto**, e cada uma pode ser **obrigatória** e/ou **oculta para o autor**. Clique em **Salvar formulário** quando terminar.

Se alguém já respondeu ao formulário, editar ou excluir uma pergunta apaga as respostas dela; o JEMS avisa antes.

Os autores preenchem esse formulário no passo **Itens extras** da submissão.

![Pré-visualização do formulário de submissão](images/manual/submission-form.png#themed "Formulário de submissão")

## Como os autores submetem

Com a trilha aberta, o autor abre a página do evento e submete à trilha. Os passos da submissão são **Autores**, **Informações iniciais**, **Tópicos** e, quando o evento tem formulário de submissão, **Itens extras**; a submissão é criada com o status **Rascunho** e passa a **Submetida** automaticamente quando todos os arquivos de trilha obrigatórios são enviados. Se a trilha estiver fechada (ou ainda não aberta), a página avisa e mostra a data. Veja o guia de [Autores](Authors) para a visão do autor.

## Retirando submissões

* Os **autores** retiram a própria submissão (botão **Retirar submissão**, com um motivo opcional) enquanto as regras da trilha permitirem. Uma submissão retirada sai do processo de revisão, mas seus dados não são apagados. O modelo _Ao retirar submissão_ é usado para notificar.
* Os **chairs** podem selecionar submissões na Lista de submissões e usar **Retirar submissões**. Submissões retiradas não recebem revisores e não avançam em um evento de várias rodadas.

## Registro de autor, copyright e apresentação

Abra _Publicação > Controles de publicação_ para acompanhar, em cada submissão, itens necessários à publicação. A página tem as seções **Geral**, **Registro de autor**, **Transferência de direitos autorais** e **Apresentação (no-show)**, mais o **Controle de publicação personalizado adicional** (controles próprios, com quem pode ver e quem pode editar cada um):

Controle | O que acompanha
-------- | ---------------
Registro de autor | Se a submissão está coberta por uma inscrição de autor no evento. Você cola a lista de IDs das submissões cobertas, um por linha.
Transferência de direitos autorais | Se os autores transferiram o copyright. Escolha o **Formulário eletrônico para transferência de copyright**: **Nenhum**, **IEEE Copyright Form (eCF)** (os autores precisam assinar o formulário eletrônico da IEEE) ou **SBC**. Também é possível colar a lista de IDs cujos direitos já foram transferidos.
Apresentação (no-show) | Se cada submissão foi apresentada pelos autores ou foi um no-show. É indicado na página da submissão (_Não definido_, _Apresentado_ ou _No-show_); os coordenadores de sessão também veem as submissões que ainda estão sem indicação de apresentação.

Os resultados aparecem em _Publicação > Status de publicação_ e como colunas da Lista de submissões (**Registro de autor**, **Transferência de direitos autorais**, **No-show**, **IEEE copyright**).

Próxima fase: **[Revisão de Artigos](Paper-Review)**
