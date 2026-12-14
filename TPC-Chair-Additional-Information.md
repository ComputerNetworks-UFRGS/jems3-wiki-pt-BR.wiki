Esta página reúne os relatórios e exportações disponíveis aos chairs, explica como as sugestões de atribuição de revisores são calculadas e descreve as outras ferramentas do chair que não pertencem a uma fase específica.

## Relatórios e exportações

Onde | O que você obtém
---- | ----------------
_Submissões > Lista de submissões_, menu **Ações** | **Baixar como página HTML** e **Baixar como planilha Excel** (a tabela como está filtrada e exibida), e **Baixar arquivos**.
_Submissões > Exportar submissões_ | O conteúdo completo das submissões como uma **Página HTML única** (uma folha por submissão, em um só arquivo) ou como um **Site local (.zip)** (uma página por submissão e um índice com busca por ID e por título). Dá para filtrar por status, grupo de submissão e grupo de TPC.
_Publicação > Download de arquivos_ | Todos os arquivos de todas as submissões em um arquivo .zip, filtrados por trilha e arquivo de trilha.
_Publicação > Exportar lista BibTeX_ | Um arquivo BibTeX do evento com as informações registradas nas submissões.
_Submissões > Estatísticas_ | Submissões por tópico, por trilha e por país dos autores, e o status das submissões.
_Revisões > Status por submissão_ e _Status por revisor_ | O andamento das revisões. Veja [Revisão de Artigos](Paper-Review).
_Revisões > Pessoas_ | **Baixar** a lista de e-mails ou uma planilha Excel do TPC.

## Sugestões de atribuição para revisores

_Revisões > Sugerir atribuição_ sugere qual membro do TPC deve revisar cada artigo. Você escolhe um de dois algoritmos; ambos usam os mesmos dados e regras, e você sempre pode alterar o resultado à mão antes de confirmar. Como os empates são resolvidos ao acaso, gerar de novo pode dar um resultado diferente.

### Notação

* _p_: número de submissões no escopo da atribuição (as que precisam de revisores)
* _t_: número de membros do TPC (revisores) selecionados
* _r_: número de revisões requeridas para cada artigo (_Revisões > Configuração > Limites de alocação de revisão_)
* _PT(x)_: lista de tópicos do x-ésimo artigo
* _TT(y)_: lista de tópicos de interesse do y-ésimo membro do TPC
* _nTT(y)_: lista de tópicos de não interesse do y-ésimo membro do TPC
* _W(x,y)_: peso (afinidade) do y-ésimo membro do TPC em relação ao x-ésimo artigo

### Peso

W(x,y) = f1 \* TT'(x,y) - f2 \* nTT'(x,y)

onde TT'(x,y) é o número de tópicos que pertencem tanto a PT(x) quanto a TT(y), nTT'(x,y) é o número de tópicos que pertencem tanto a PT(x) quanto a nTT(y), e f1 e f2 são o **fator de incremento dos tópicos DE interesse** e o **fator de decremento dos tópicos SEM interesse** (ambos 1 por padrão, ajustáveis em **Configurações avançadas**).

Por exemplo, com os fatores padrão, se PT(x) = {'a', 'k', 't', 'z'}, TT(y) = {'a', 't'} e nTT(y) = {'k'}, então W(x,y) = 2 - 1 = 1.

Em um evento de várias rodadas, o peso também aumenta ou diminui em 2 quando o membro revisou o artigo na rodada anterior, se você escolher preferir (continuidade) ou evitar (olhar novo) quem já revisou.

### Quem pode ser sugerido

Um membro do TPC nunca é sugerido para um artigo quando:

* o membro é um dos autores do artigo;
* o membro está na lista de conflitos de algum dos autores do artigo;
* o membro já tem uma revisão (ou atribuição) do artigo, ou já a recusou antes;
* em um evento de várias rodadas, o membro revisou o artigo em uma rodada anterior e a rodada não permite que ele revise de novo.

Uma revisão excluída ou declinada não conta como vaga preenchida. As revisões que o membro já tem contam na sua carga de trabalho.

### Limites de carga

Os dois algoritmos equilibram a carga com dois valores:

* mMin = (int) p\*r/t
* mMax = (mMin != p\*r/t) ? (mMin + 1) : mMin

Em palavras: cada membro deve receber aproximadamente o mesmo número de revisões, mMin ou, quando a divisão não é exata, no máximo mMax.

### Maior afinidade primeiro (padrão do JEMS1/JEMS2)

Monta uma matriz com os membros do TPC nas colunas, os artigos nas linhas e W em cada célula, e percorre as células do maior para o menor peso (empates em ordem aleatória). Faz quatro passadas; em cada uma, uma célula só é usada se o artigo ainda precisa de revisões e as regras acima valem, além de:

1. o membro deu **bid** no artigo e tem menos de mMin revisões;
2. como na passada 1, mas o membro tem menos de mMax revisões;
3. como na passada 1, mas ignorando o bid, ou seja, baseada só nos tópicos de interesse;
4. como na passada 3, mas com o limite mMax.

### Satisfação justa dos bids (padrão do JEMS3)

A satisfação de um membro é quantos dos artigos em que ele deu bid foram de fato atribuídos a ele. Este algoritmo tenta elevar a satisfação mínima, para que ninguém fique sem nenhum dos seus bids. Ele tem duas fases:

* **A. Bids.** Repetidamente, entre os membros que ainda têm um bid em um artigo que precisa de revisores (e estão abaixo do limite mMax), escolhe o membro **mais carente**: o que tem menos bids atendidos (contando os já atendidos em atribuições anteriores), depois o que tem menos opções restantes, depois o de menor carga e, por fim, ao acaso. Para esse membro escolhe, entre os bids dele, o artigo **mais difícil de preencher** (o que tem menos outros interessados ainda disponíveis), desempatando pela afinidade de tópicos.
* **B. Afinidade.** Como as passadas 3 e 4 do algoritmo anterior (limite mMin e depois mMax), preenche as vagas restantes pelos maiores pesos, para que todo artigo alcance o número de revisões requerido mesmo sem bids suficientes.

Depois de gerar, a página mostra a **satisfação dos bids** (média e mínima). 100% significa que o membro recebeu todos os bids que cabiam na sua carga.

> **Aviso.** Os algoritmos não garantem que toda submissão receba o número mínimo de revisões (por exemplo, quando poucos membros são elegíveis). Confira sempre as vagas em aberto no último passo antes de atribuir.

## Outras ferramentas do chair

### Grupos de TPC

Um **grupo de TPC** é um conjunto nomeado de membros do TPC, por exemplo "Area chairs". Em _Revisões > Pessoas_ (aba **Membros do TPC**), use a coluna **Grupo** para escolher o grupo de um membro ou para criar e excluir grupos. Para mudar vários membros de uma vez, marque as linhas e clique em **Atribuir a grupo** (escolha _Nenhum_ para limpar o grupo). Os grupos servem para filtrar os membros nas sugestões de atribuição, para escolher quem revisa em cada rodada de um evento de [várias rodadas](Multi-Round-Review), como filtro de destinatários de e-mail e como coluna e filtro da Lista de submissões (**Grupo de TPC**).

### Grupos de submissões

Um **grupo de submissão** (chamado "paper group" em algumas telas) reúne submissões, por exemplo por tema ou por sessão. Em _Submissões > Lista de submissões_, mostre a coluna **Grupo de Submissão** (menu de colunas, grupo _Submissão_) e escolha um grupo para cada submissão ou crie um novo. Os grupos servem para filtrar a lista, as sugestões de atribuição, as exportações e os destinatários de e-mail, e estão disponíveis nos modelos de e-mail de aceite e rejeição como `{{paper_group}}`.

### E-mails

* _E-mails > Enviar E-mail_ envia uma mensagem a um grupo de pessoas: **Autores** (filtrados por status, trilha e grupo de submissão) ou **Revisores** (todo o TPC, membros do TPC com revisões pendentes, revisores, revisores com revisões pendentes ou coordenadores de sessão; filtrados por grupo de TPC e grupo de submissão), além de outros usuários. Você pode copiar os chairs do evento ou a si mesmo e exportar a lista de destinatários.
* _E-mails > Status de e-mail_ lista os e-mails enviados pelo evento, com status (**Enviado**, **Pendente**, **Declinado**), assunto e destinatários. Você pode ler a mensagem e **Reenviar e-mail**.
* _E-mails > Modelos de e-mail_ edita todos os modelos do evento; veja [Submissão de Artigos](Paper-Submission).

### Programa (sessões)

_Programa > Visão de calendário_ organiza o programa do evento: crie sessões com título, cor, início e fim, um ou mais coordenadores de sessão, as submissões de cada sessão e quem pode ver os arquivos. _Programa > Visão de página_ mostra o programa como uma página. Os coordenadores de sessão têm guia próprio: [Coordenador de Sessão](Session-Chair).

### Publicação

O grupo **Publicação** tem _Controles de publicação_ (registro de autor, transferência de direitos autorais, apresentação, controles personalizados), _Status de publicação_, _Anais do evento_ (passos: ISBN/ISSN, Conteúdo, Arquivo de trilha, Seções da SOL, Índices, Pré-visualização e Gerar), _Download de arquivos_ e _Exportar lista BibTeX_. Veja [Submissão de Artigos](Paper-Submission) e o guia do [Coordenador de Publicações](Publication-Chair).

### Certificados

_Submissões > Modelo de certificado_ é um editor do certificado de apresentação: adicione caixas de texto (digite `{{` para inserir variáveis como o título e os autores), imagens e um fundo, veja a prévia com dados de exemplo, baixe um PDF de teste e importe ou exporte o modelo (.zip ou .json). Quando o evento tem um modelo, o botão **Emitir certificado** da página da submissão fica habilitado (apenas para os status de submissão que permitem).

### Submissões excluídas

_Submissões > Submissões excluídas_ lista as submissões que foram excluídas da Lista de submissões (ação **Excluir submissões**).

### Verificação de similaridade (Docoloc)

Em _Revisões > Configuração_, a seção **Habilite a verificação de similaridade usando uma conta Docoloc** pede o usuário e a senha do Docoloc do evento. Depois disso, na Lista de submissões, selecione submissões e use **Verificar similaridade**; a coluna **Verificação de similaridade** e a janela de resultado mostram a porcentagem de similaridade e a URL do relatório. A verificação é recusada quando o arquivo já foi enviado, tem tipo inválido, o login no Docoloc falha ou o relatório ainda não está pronto.

### Dataverse (entrega de artefatos)

Os eventos podem depositar o artefato de cada artigo (um arquivo ZIP) no Dataverse da SBC. A administração libera o recurso para o evento (o chair pode pedi-lo ao solicitar o evento). Depois:

1. Em _Evento > Informações_, seção **Dataverse**, clique em **Conectar com o Dataverse** e escolha a coleção do evento (ou use a coleção do evento-pai). Por padrão é usado o Dataverse da SBC; um evento também pode usar outro servidor Dataverse, cadastrado com o token de API da sua conta (guardado cifrado).
2. Em _Submissões > Trilhas_, uma trilha pode escolher uma **Subcoleção do Dataverse**, e cada arquivo de trilha pode ser marcado como **Integrar**. Com a trilha salva, um arquivo de trilha que aceita apenas o formato "Other" (o ZIP do artefato) pode ter **regras de validação**: arquivos obrigatórios no ZIP, sem executáveis, declaração do autor ou metadados obrigatórios (descrição, palavras-chave, links).
3. Escolha quando o artefato é enviado com **Enviar ao Dataverse quando o artigo for aceito**: desligada, o artefato vai ao Dataverse como rascunho logo depois do upload e aguarda a sua validação; ligada, só é enviado depois que o artigo é aceito e você **notifica os autores**, e vai direto para a revisão da SBC. A escolha é travada quando já existem datasets.
4. Em _Submissões > Entregas no Dataverse_ (exibida só para eventos conectados a uma coleção), acompanhe cada entrega, filtre por situação e **Aprove** (o rascunho vai para a revisão da SBC) ou **Peça ajustes** (o seu comentário é mostrado ao autor). A bibliotecária da SBC publica o dataset e gera o DOI.

A Lista de submissões e _Publicação > Status de publicação_ podem mostrar a situação no Dataverse, o DOI do dataset e os selos de artefato (Disponível, Funcional, Sustentável, Reprodutível).

### Uploads em lote

O superusuário pode habilitar, por evento, três uploads em lote em _Evento > Informações > Funções extras_: **Upload de usuários/autores** e **Upload de submissões** (em _Submissões_) e **Upload de atribuição de revisões** (em _Revisões_). Os chairs passam então a ver os itens correspondentes no menu.

### Acessibilidade

Todo usuário pode abrir o painel de **Acessibilidade** (um botão disponível em todas as páginas) para ajustar a interface: perfis (Baixa visão, Dislexia, TDAH e concentração, Sensível a movimento), tamanho do texto, fonte, espaçamentos, alto contraste, filtros de cor, destaque de links, foco reforçado, cursor ampliado, animações pausadas, guia ou máscara de leitura, um modo foco para as páginas de submissão e de revisão e o tradutor VLibras. O painel também lista os atalhos de teclado e leva a "Sobre a acessibilidade do JEMS".

![Painel de acessibilidade](images/manual/accessibility-panel.png#themed "Painel de acessibilidade")
