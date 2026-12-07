Na última fase, os chairs analisam as revisões, decidem quais artigos são aceitos e rejeitados e notificam os autores. No JEMS a decisão tem dois passos separados: primeiro você **define o status** de cada submissão e só depois **notifica os autores**. Os autores não veem nada até serem notificados.

## 1. Analise os artigos

Abra _Submissões > Lista de submissões_. Ela lista todas as submissões do evento e é a principal ferramenta desta fase.

* A **busca** e os **Filtros** (por status, trilha, tópico, grupo de submissão, grupo de TPC e mais) reduzem a lista. Clique em **Filtros** para abri-los; o número no botão mostra quantos estão ativos.
* O menu de **colunas** escolhe o que é exibido, nos grupos _Submissão_, _Autores_, _Evento_, _Revisões e notas_, _Outros_ e _Controles de publicação_. As colunas de notas são **Notas individuais**, **Média das notas**, **Span das notas**, **# revisões**, **# mensagens de discussão** e **Rebuttal**.
* Clique no cabeçalho de uma coluna de nota para ordenar. Os artigos com as médias mais altas são os que receberam as melhores notas dos revisores: **Avg.** é a média simples e **WAvg.** é a média global (ponderada). As duas são calculadas com as notas e com os pesos do formulário de revisão (veja [Revisão de Artigos](Paper-Review)). Os pesos do formulário de revisão ainda podem ser alterados depois que as revisões terminam, mas os demais itens do formulário não devem ser modificados.
* A legenda no rodapé mostra quantas submissões há em cada status, e a chave **Colorir linhas com status de submissão** pinta as linhas pelo status.
* O menu **Ações** (três pontos) exporta a lista: **Baixar como página HTML** e **Baixar como planilha Excel**. **Baixar arquivos** baixa os arquivos submetidos. Em eventos de várias rodadas a lista também tem a coluna **Rodada**; veja [Revisão em Várias Rodadas](Multi-Round-Review).

![Lista de submissões](images/manual/submissions-list.png#themed "Lista de submissões")

## 2. Defina o status das submissões

Selecione as submissões (marque as linhas) e use a barra que aparece na parte de baixo, ou mude o status de um artigo diretamente na linha dele.

Ação | O que faz
---- | ---------
Alterar status | Define o status das submissões selecionadas como **Submetida**, **Aceita**, **Rejeitada** ou **Rascunho**.
Retirar submissões | Marca como retiradas: saem do processo de revisão (seus dados não são apagados).
Excluir submissões | Move para _Submissões > Submissões excluídas_.
Verificar similaridade | Só se a verificação de similaridade estiver habilitada no evento.
Copiar | Copia as linhas selecionadas para a área de transferência.

Uma submissão começa como **Rascunho** e passa a **Submetida** automaticamente assim que o autor envia todos os arquivos de trilha obrigatórios. **Aceita** e **Rejeitada** são decisões suas.

> Mudar o status para Aceita ou Rejeitada **não** é mostrado aos autores até que eles recebam a notificação. Até lá eles continuam vendo **Submetida**. Depois de notificados, os autores podem ler os comentários (revisões) e o status final.

## 3. Notifique os autores

1. Abra _Submissões > Notificar autores_. A página lista as submissões aceitas e rejeitadas que aguardam notificação, com atalhos para selecionar todas as aceitas ou todas as rejeitadas.
2. Selecione as submissões que você quer notificar.
3. Uma prévia ("Notificação exemplo") mostra o e-mail que será enviado. Clique no link **Clique aqui para editar o modelo de e-mail utilizado** para editá-lo (os modelos são _Ao aceitar submissão_ e _Ao rejeitar submissão_, que podem incluir as revisões com `{{all_reviews}}`).
4. Clique em **Notificar autores**.

Gostaria que a mensagem de aceite fosse diferente para alguns artigos, por exemplo para artigos e tutoriais? Notifique por grupos: selecione os artigos do primeiro grupo, edite o modelo, clique em **Notificar autores**, depois selecione o grupo seguinte, mude o modelo e notifique de novo.

Outras observações:

* Quando a trilha tem arquivos para a versão final (por exemplo, a camera-ready), configure-os na trilha, como descrito em [Submissão de Artigos](Paper-Submission).
* **Notificar submissões pendentes** (no menu **Ações** da Lista de submissões) envia e-mail aos autores que não terminaram a submissão (modelo _Ao faltar manuscrito_). Age sobre todas as submissões pendentes do evento, não só sobre as selecionadas.
* Em um evento de várias rodadas, a notificação da **última rodada** é a decisão final. Um resultado parcial (as revisões de uma rodada) pode ser enviado antes, com **Notificar resultado**, sem substituir este passo.
* Se o evento entrega artefatos ao Dataverse quando o artigo é aceito, notificar os autores aceitos é também o que envia o artefato deles. Veja [Informações Adicionais](TPC-Chair-Additional-Information).

## Depois da seleção

O Checklist (_Evento > Checklist_) lista estas tarefas na **Fase de seleção**: _Ranking de submissões_, os e-mails de submissão aceita e rejeitada e _Notificar autores_. Em seguida, os grupos **Programa** e **Publicação** ajudam a organizar as sessões e os anais; veja [Informações Adicionais](TPC-Chair-Additional-Information).
