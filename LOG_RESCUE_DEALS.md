# Log do projeto Rescue Deals

## Estado do projeto em 5 de dezembro de 2026

O Rescue Deals é um projeto de Interação Humano-Computador de Giovani Lorenzo Moraga Susin, Gabriel Vicente Pulz Volker e João Villanova do Amaral. A proposta é reduzir o desperdício de alimentos próximos da validade permitindo que lojas publiquem ofertas de itens identificados, com preço, validade e informações alimentares visíveis para o cliente. A compra prevê retirada na loja.

A Sprint 2 documentou a evolução do protótipo em papel para a alta fidelidade no Figma e modelou os fluxos em CTT (ConcurTaskTrees). As decisões registradas incluem carrinho de uma loja por vez, preferências alimentares no perfil e favoritos de produtos e lojas. Na loja, o cadastro prevê leitura de código de barras, digitação do código ou preenchimento manual, seguidos de conferência, rótulos, disponibilidade, revisão e publicação. No cliente, o percurso passa por ofertas, detalhes, carrinho, pagamento simulado e confirmação com código de retirada.

O Figma consultado tem uma tela inicial para escolher entre cliente e loja. O design também inclui mapa de lojas, pedidos, favoritos, preferências, remoção e renovação de produtos e confirmação de troca do carrinho ao selecionar ofertas de outra loja. Na apresentação interativa, foram abertas as telas iniciais dos dois perfis.

A Sprint 3 já conta com dois estudos somativos no Maze, um por fluxo, com relatórios e dados brutos. A próxima entrega pede apresentação com recapitulação da proposta, descrição do redesign, demonstração do protótipo final, hipóteses, variáveis independentes e dependentes, protocolo, dados dos questionários, caracterização da amostra, análise qualitativa e estatística quando apropriada e discussão dos problemas e acertos. A submissão deve ser única por grupo, em ZIP ou via GitHub, com nomes dos integrantes, slides, documentos produzidos, .fig final ou link recuperável e scripts ou notebook da análise. A orientação sugere pelo menos dez usuários e envio antes da aula.

Fontes do projeto

- Slides da Sprint 2 em `output/sprint2/`.
- [Design no Figma](https://www.figma.com/design/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals-%C2%B7-IHC?node-id=0-1) e [protótipo interativo](https://www.figma.com/proto/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals-%C2%B7-IHC?node-id=0-1).
- [Instruções da Sprint 3](sprint%203/instructions_sprint3.txt), [relatório do cliente](sprint%203/cliente_report.pdf), [relatório do lojista](sprint%203/lojista_report.pdf), [CSV do cliente](sprint%203/cliente_responses.csv) e [CSV do lojista](sprint%203/lojista_responses.csv).

## Histórico de interações

### 2026-12-05 · Abertura do log e revisão da avaliação somativa

A pedido do grupo, foi registrado o estado do projeto, revisado o material da Sprint 2, consultados os dois links do Figma e cruzados os relatórios do Maze com os CSVs. Esta entrada documenta a análise descritiva inicial para a próxima entrega.

#### Amostra e conclusão

| Fluxo | Sessões iniciadas | Estudos concluídos | Sessões incompletas | Colunas no CSV |
|---|---:|---:|---:|---:|
| Cliente | 22 | 13 (59%) | 9 | 94 |
| Lojista | 13 | 10 (77%) | 3 | 85 |

Todos os registros incluem consentimento. Há oito valores de `Tester ID` em comum entre os estudos, todos em sessões completas, o que indica sobreposição entre as amostras. No cliente, 17 de 22 pessoas tinham entre 18 e 34 anos. No lojista, 10 de 13 declararam nenhuma das relações listadas com estabelecimentos alimentícios, incluindo 8 de 10 entre as sessões completas. No total de 13, duas pessoas trabalhavam ou já haviam trabalhado em estabelecimento do setor e uma tinha familiar proprietário.

#### Resultados por tarefa

As durações médias vêm dos relatórios. O denominador é o número de respostas da missão ou da pergunta associada. Nas tarefas de exploração livre, as respostas à pergunta complementar fornecem a evidência de desempenho. O percentual de cliques fora do alvo reproduz o agregado do relatório, calculado pela soma dos cliques classificados como misclick dividida pela soma de cliques da missão.

| Fluxo | Tarefa | Resultado observado | Duração média | Cliques fora do alvo |
|---|---|---|---:|---:|
| Cliente | Encontrar oferta e identificar alergênicos | 18/21 marcaram “Contém glúten”. 13/21 marcaram apenas essa opção. | 82,0 s | — |
| Cliente | Reservar e pagar | 16/16 chegaram à tela-alvo. 15/16 relataram concluir sem ajuda. | 21,6 s | 34,6% |
| Cliente | Configurar alergias | 11/14 chegaram à tela-alvo. 12/14 relataram concluir sem ajuda. | 25,4 s | 64,6% |
| Cliente | Favoritar e localizar nos favoritos | 12/14 concluíram, 7 pelo caminho direto e 5 por caminhos indiretos. | 21,2 s | 39,7% |
| Cliente | Encontrar a loja mais próxima | 13/13 escolheram “Mercado do Bairro”. | 39,9 s | — |
| Lojista | Cadastrar produto | 12/12 concluíram, 8 pelo caminho direto e 4 por caminhos indiretos. | 105,1 s | 64,2% |
| Lojista | Definir rótulos e horário e publicar | 9/10 concluíram, 3 pelo caminho direto e 6 por caminhos indiretos. | 63,5 s | 26,2% |
| Lojista | Consultar pedidos aguardando confirmação | 9/10 responderam “2” e 1 respondeu “3”. As duas categorias de pedidos tinham o mesmo número na interface, segundo comentário de um participante. | 41,4 s | — |
| Lojista | Corrigir estoque removendo produto | 10/10 concluíram, 8 pelo caminho direto e 2 por caminhos indiretos. | 15,1 s | 10,9% |

Relatório do cliente, páginas 7–9, 17–18, 25–26, 33–34 e 46–48. Relatório do lojista, páginas 7–8, 19–20, 37–40 e 46–47.

#### Leitura dos achados

- **Cliente.** O mapa e o pagamento tiveram boa conclusão. Na primeira tarefa houve dificuldade com a imagem do pão, o texto do enunciado e elementos de busca e filtro com interação limitada no protótipo. Em restrições alimentares houve dificuldade para localizar a opção no perfil e confusão entre “intolerância à lactose” no enunciado e “contém leite” na interface. Em favoritos, vários participantes tentaram tocar o coração no card da vitrine, que abria os detalhes do produto. Também houve relatos de que o coração da vitrine continuava vazio após favoritar o item.
- **Lojista.** A leitura por código de barras foi elogiada. O cadastro atingiu 100% de conclusão, mas teve a maior duração média do fluxo e 64,2% de cliques fora do alvo. A configuração de horário gerou dúvidas com os controles de ajuste e com o botão “Revisar”. A remoção do produto foi rápida e teve conclusão de 100% nessa missão.
- **Percepção final.** No cliente, 11/13 avaliaram a facilidade de uso com 4 ou 5 de 5, 12/13 preferiram conhecer o produto exato e 6/13 disseram que usariam o app, com 4 “Talvez” e 3 “Não”. No lojista, 10/10 deram 4 ou 5 de 5 para facilidade de uso e 10/10 disseram que usariam o app no cenário hipotético de ter uma loja. O perfil da amostra limita a interpretação dessa intenção como adoção comercial.
- **Interpretação.** Sucesso no Maze, conclusão autorrelatada e acerto da resposta medem coisas diferentes. Os caminhos registrados e os comentários ajudam a distinguir atritos da interface de interações ausentes no protótipo e de problemas do enunciado. As escalas finais incluem nove itens semelhantes aos do SUS em cada fluxo. O escore SUS padrão exige os dez itens.
- **Limitação do teste no Maze.** Alguns participantes relataram à equipe que o protótipo foi exibido de forma inadequada no Maze em determinados dispositivos, principalmente em dispositivos móveis. O relato será mencionado nos slides da Sprint 3 como uma limitação da avaliação somativa, pois problemas de exibição podem ter interferido na interação com o protótipo.

#### Dados disponíveis para análise

| Dados nos CSVs | Conteúdo |
|---|---|
| Sessão | Maze ID, Tester ID, número do registro, data/hora de início e de conclusão ou `Not finished`, e duração total do estudo em segundos. |
| Contexto | Consentimento, faixa etária, área de atuação, apps já usados, dispositivo, sistema, fabricante e modelo quando preenchidos, navegador e versão, idioma e recrutamento. No cliente há frequência de compra de comida online. No lojista há vínculo com o setor alimentício. |
| Missão | Tipo de missão, sequência de telas e contagem de cliques. Nas missões com meta ou caminho definido também há status, informações de sucesso ou saída, número e taxa de cliques fora do alvo e número de páginas com esses cliques. |
| Após cada tarefa | Conclusão percebida e necessidade de ajuda, facilidade/dificuldade, tempo percebido, comentário e classificação de sentimento do Maze. Nas explorações livres há respostas sobre alergênicos, loja mais próxima ou número de pedidos. |
| Questionário final | Nove itens de percepção de usabilidade, comentários, intenção de uso e justificativa. Cliente também informa preferência por produto identificado ou sacola surpresa. Lojista avalia se o cadastro seria rápido o suficiente no fim do expediente. |
| Informações dos relatórios | Os PDFs trazem duração média por missão, taxas agregadas e, em algumas missões, mapas de calor e análise por tela. Os CSVs trazem duração total do estudo, sem tempo individual por missão, coordenadas dos cliques ou gravações. |

Nas próximas entradas, acrescentar a data, a solicitação, o trabalho feito, os resultados ou decisões e os pontos que ficaram pendentes.


### 2026-12-05 · Favoritar diretamente na vitrine

O teste do Maze mostrou que participantes tentavam usar o coração do card para salvar a oferta. No Figma, os corações das ofertas disponíveis agora adicionam ou removem favoritos sem navegar para outra tela. O ícone preenchido confirma a seleção. A mudança vale na vitrine padrão e na filtrada, e a aba Favoritos exibe os produtos salvos e permite removê-los. O card de produto esgotado conserva seu comportamento original.

No modo de apresentação, foi verificado que pão e iogurte podem ser salvos na vitrine, que a remoção de um mantém o outro na lista e que a remoção do último mostra a mensagem de lista vazia. O filtro de produtos com leite continua acessível pelo perfil e foi possível favoritar banana e tomate na vitrine filtrada. O toque no corpo do card do pão abriu os detalhes e permitiu avançar pelo carrinho até a confirmação do pagamento simulado.

[Protótipo do cliente](https://www.figma.com/proto/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals-%C2%B7-IHC?node-id=66-540&starting-point-node-id=66%3A504&scaling=scale-down)


### 2026-12-05 · Redesign do ajuste de estoque do lojista

Os 10 participantes que chegaram à tarefa de remoção concluíram a ação. Um participante perguntou como reduzir a quantidade quando houvesse mais unidades. O comentário levantou uma oportunidade de redesign para o caso de perda de apenas parte do estoque, que não fazia parte da tarefa original.

Entre as duas propostas visuais, a equipe escolheu a opção B. Foi implementado no Figma o botão **Editar quantidade**, no rodapé dos detalhes do produto, acima de **Remover produto**. A tela de edição abre com o valor salvo e tem controles **−** e **+**. **Salvar quantidade** atualiza os detalhes. **Cancelar** e a seta de voltar descartam o ajuste. Ao salvar zero, a oferta recebe o selo **Esgotado** nos detalhes e na lista de produtos da loja. A alteração é simulada no fluxo do lojista.

No modo de apresentação, foi verificado o aumento de quantidade, a redução de uma unidade sem remover o produto, a atualização do valor nos detalhes, o cancelamento, o limite inferior de zero, o selo de esgotado e a confirmação da remoção completa.

Para os slides da Sprint 3, apresentar este ajuste como oportunidade levantada por um participante. Incluir também a ação direta de favoritar na vitrine e as demais mudanças do protótipo realizadas neste projeto, relacionando cada redesign à observação que o motivou quando houver evidência.

[Protótipo do lojista · Detalhes do produto](https://www.figma.com/proto/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals-%C2%B7-IHC?node-id=54-422&scaling=scale-down)


### 2026-12-05 · Redesign do seletor de horário da oferta

Na tarefa de rótulos e horário do Maze, 9 de 10 participantes concluíram e 3 seguiram o caminho direto. Os comentários apontaram dificuldade com os vários botões de incremento e decremento. A equipe aprovou a prévia de um painel inferior com rodas de horas e minutos.

No protótipo do lojista, tocar em **Início** ou **Fim**, na tela de disponibilidade, abre o seletor com o horário atual. As duas colunas rolam independentemente e permitem escolher qualquer hora ou minuto com um toque. O horário escolhido aparece na faixa verde. **Confirmar** aplica a escolha à linha correspondente e **Cancelar** descarta a alteração. No Figma, o toque seleciona o valor após a rolagem, sem seleção automática quando a coluna para.

No modo de apresentação, foi testada a atualização do início para 19:17 e do fim para 21:01, além do cancelamento de uma mudança. Os dois valores apareceram na revisão, na confirmação de publicação e nos detalhes do produto publicado. Incluir o redesign nos slides da Sprint 3 como resposta aos comentários sobre a configuração de horário.

[Protótipo do lojista · Disponibilidade](https://www.figma.com/proto/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals-%C2%B7-IHC?node-id=3-66&scaling=scale-down)


### 2026-12-05 · Redesign da data da oferta

A equipe aprovou o calendário mensal em painel inferior. No fluxo do lojista, tocar em **Data da oferta** abre o mês da data confirmada, com o dia marcado. As setas navegam pelos meses demonstrados, de agosto a outubro de 2026. Tocar em um dia move o destaque. **Confirmar** aplica a escolha e **Cancelar** descarta a alteração. A data salva acompanha a revisão e, após publicar, aparece na confirmação e nos detalhes da oferta.

No modo de apresentação, foi verificada a navegação entre agosto, setembro e outubro, incluindo a sexta linha de agosto, o destaque do dia selecionado, o cancelamento de uma escolha em outubro e a publicação simulada com a data de 24/09/2026. O calendário deve ser apresentado nos slides da Sprint 3 junto do redesign do horário, como uma melhoria da etapa de disponibilidade.

[Protótipo do lojista · Disponibilidade](https://www.figma.com/proto/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals-%C2%B7-IHC?node-id=3-66&scaling=scale-down)


### 2026-12-05 · Descrição opcional do produto

Na avaliação somativa, surgiu a sugestão de permitir que o lojista descrevesse o produto e registrasse observações sobre sua condição. A equipe aprovou a inclusão da opção **Adicionar descrição** abaixo do preço de venda em **Dados do produto**. A descrição é opcional, pode ser revisada antes de publicar e aparece abaixo do preço nos detalhes do produto da loja.

No fluxo do cliente, **Descrição do produto** aparece recolhida abaixo de **Conservação** quando a oferta foi publicada com descrição. O toque expande ou recolhe o texto. O conteúdo da tela pode rolar para manter os alergênicos acessíveis, com o botão de adicionar ao carrinho fixo. O protótipo simula o preenchimento com **Usar descrição de exemplo** e permite limpar o texto. A edição livre é um comportamento previsto para o aplicativo.

No modo de apresentação, foi testado salvar e publicar “Embalagem com leve amassado, lacre intacto.”, conferir o texto nos detalhes da loja, expandir e recolher a descrição no cliente e acessar os alergênicos por rolagem. Também foi publicada uma oferta sem descrição, confirmando que o controle fica oculto no cliente e que o acesso ao carrinho funciona. Incluir a mudança nos slides da Sprint 3 como resposta à sugestão do lojista.

[Protótipo · Escolha do perfil](https://www.figma.com/proto/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals-%C2%B7-IHC?node-id=66-504&scaling=scale-down)


### 2026-12-05 · Descrição no acesso direto do cliente

Ao abrir os detalhes da oferta do pão diretamente em uma sessão nova, a descrição estava oculta porque o estado publicado iniciava vazio. A oferta de demonstração passou a iniciar com “Embalagem com leve amassado, lacre intacto.” já como descrição publicada. O cliente encontra o controle abaixo de **Conservação**, com o texto recolhido até tocar. Publicar uma oferta sem descrição continua ocultando a seção.


### 2026-12-05 · Descrição integrada ao cartão da oferta

Após aprovar a prévia, a equipe pediu que o texto ficasse em preto. A descrição passou a ocupar a última linha do cartão de informações do cliente, imediatamente abaixo de **Conservação**, com separador, ícone e alinhamento das demais informações. O título e o corpo da descrição usam preto. A mudança foi aplicada nos detalhes normais e na oferta favoritada. No modo de apresentação, foram verificadas a posição da linha, a expansão do texto dentro do cartão e a visibilidade do rótulo de alergênicos com a seção recolhida.


### 2026-12-05 · Padronização dos textos de compra no cliente

Na tarefa de pagamento do Maze, um participante questionou a mensagem “Reserva confirmada!” após pagar. A equipe optou por **Pedido confirmado!** nas duas confirmações. A mensagem do pão (C04) passou a usar o mesmo texto que a da banana (C20). Na oferta esgotada (C05), a mensagem informa diretamente que o bolo acabou e sugere consultar outras ofertas. Nos carrinhos do pão e da banana (C14 e C18), o aviso passa a dizer “Os itens do carrinho ainda podem esgotar. Confira a disponibilidade antes de pagar.” As mudanças se aplicam à redação das telas.


### 2026-12-05 · Dispositivo e exibição no Maze

A apresentação da Sprint 3 vai mencionar, como limitação da avaliação somativa, os relatos de exibição inadequada do protótipo no Maze, principalmente em celulares. No fluxo do cliente, um participante em iPhone com Mobile Safari relatou que a barra do navegador ocultava o menu inferior e que rolar a lista de produtos não resolveu. Essa sessão foi concluída. Nos CSVs, concluíram o estudo 6 de 13 sessões em celular no cliente e 4 de 7 no lojista. Em Windows, foram 7 de 8 e 6 de 6, respectivamente. O tipo de dispositivo aparece em branco nas sessões em Windows. A única sessão em tablet foi no fluxo do cliente e ficou incompleta. A diferença na conclusão é descritiva. Os registros não permitem estimar quantas sessões tiveram falhas de exibição nem atribuir a elas as interrupções.


### 2026-12-05 · Plano de análise dos dados do Maze

#### 1. Frequência de compra e duração do estudo do cliente

A equipe vai investigar se participantes que compram comida online com maior frequência levaram menos tempo para concluir o estudo do cliente. A frequência declarada de compra será tratada como variável ordinal e a duração total da sessão, em segundos, como desfecho. A análise usará a correlação de Spearman nas 13 sessões concluídas. O tempo registrado inclui as respostas aos questionários. Uma análise por tarefa exigiria os tempos individuais, ausentes no CSV. A categoria de compra duas ou mais vezes por semana será mantida na descrição das sessões iniciadas, com a indicação de que nenhuma das três sessões desse grupo foi concluída.

#### 2. Cliques fora do alvo e dificuldade percebida

Para cada tarefa elegível, será calculada a correlação de Spearman entre a proporção de cliques fora do alvo registrada pelo Maze e a nota de dificuldade percebida da mesma tarefa. A escala de 1 a 5 será orientada para que valores maiores indiquem maior dificuldade. Será usada uma observação por participante em cada tarefa, com o número de pares válidos informado por análise. No cliente, as tarefas elegíveis são Reservar e pagar, Configurar alergias e Favoritar. No lojista, são Cadastrar um produto, Rótulos e horário e Corrigir o estoque.

#### 3. Cliques fora do alvo e comentários negativos

Nas mesmas tarefas, será comparada a distribuição da proporção de cliques fora do alvo entre participantes com e sem comentário negativo avaliável sobre a tarefa. O código 1 indicará crítica ou relato de dificuldade. O código 0 indicará resposta avaliável sem esse conteúdo. Respostas em branco serão tratadas como ausentes. Serão apresentados o número de participantes por grupo e os valores individuais por tarefa. A codificação representa comentários negativos, incluindo relatos de dificuldade.

#### 4. Nuvens de palavras sobre a percepção geral

Serão produzidas duas nuvens, uma para o cliente e outra para o lojista, a partir das respostas abertas sobre o que os participantes mais gostaram, o que os incomodou ou confundiu e quais melhorias sugeriram. As duas usarão os mesmos critérios. Respostas neutras ou sem conteúdo específico, como “não”, “nada” e “sem sugestões”, serão excluídas. Quando uma negação comunicar um problema, será preservado o tema mencionado. Por exemplo, “não consegui alterar o horário” contribuirá como “alterar horário”. Expressões com significado conjunto, como “barra de menus” e “código de barras”, serão mantidas. Cada termo ou expressão será contado uma vez por participante, mesmo que apareça em várias respostas. O tamanho indicará o número de participantes que mencionaram o tema, e exemplos de comentários darão contexto às menções.


### 2026-12-05 · Perfil descritivo da avaliação somativa

A seção de perfil foi executada no [notebook sprint_3.ipynb](https://colab.research.google.com/drive/1LMpIdR1oAcpaoyuURQAkLmX3-GYtwet6) a partir dos CSVs do Maze e salva com os resultados no arquivo original da pasta IHC. A descrição inclui todas as sessões consentidas, inclusive as incompletas. No cliente, foram 22 sessões consentidas e 13 concluídas. Dezessete pessoas tinham entre 18 e 34 anos e 13 declararam comprar comida online pelo menos mensalmente. No lojista, foram 13 sessões consentidas e 10 concluídas. Dez pessoas declararam não ter nenhum dos vínculos listados com estabelecimentos alimentícios. Os gráficos de perfil do cliente, perfil do lojista e dispositivos foram exportados como PNG para `output/sprint3/perfil` e enviados para revisão antes de serem usados nos slides.


### 2026-12-05 · Gráficos de conclusão por dispositivo

Foi acrescentada ao notebook da Sprint 3 a comparação entre sessões concluídas e incompletas por tipo de dispositivo, separada por fluxo. No cliente, foram concluídas 6 de 13 sessões em celular, 7 de 8 em Windows com tipo ausente e 0 de 1 em tablet. No lojista, foram concluídas 4 de 7 em celular e 6 de 6 em Windows com tipo ausente. A figura em PNG foi exportada para `output/sprint3/perfil/conclusao_por_dispositivo.png`. As proporções são descritivas e os dados disponíveis não identificam por que as sessões foram interrompidas.


### 2026-12-05 · Conclusão em celulares Android e iOS

O notebook da Sprint 3 passou a incluir um gráfico de conclusão restrito às sessões em celular. No cliente, concluíram 5 de 7 sessões em Android (71,4%) e 1 de 6 em iOS (16,7%). No lojista, concluíram 3 de 4 em Android (75%) e 1 de 3 em iOS (33,3%). O gráfico foi exportado para `output/sprint3/perfil/conclusao_android_ios.png`. A comparação é descritiva e não permite atribuir as interrupções ao sistema operacional ou a falhas de exibição.


### 2026-12-05 · Análise 1 executada: frequência de compra e duração

A associação entre frequência de compra online e duração total do estudo do cliente foi analisada no `sprint_3.ipynb` entre as 13 sessões concluídas. A correlação de Spearman foi negativa (ρ = −0,4112), com p unilateral exato por permutação de 0,0816 (17.648 de 216.216 permutações). A direção foi compatível com a hipótese e a evidência foi inconclusiva. A faixa de duas ou mais compras por semana teve três sessões iniciadas e nenhuma concluída, por isso ficou fora da correlação. A duração inclui tarefas e questionários. O gráfico com as durações individuais e os denominadores por faixa foi salvo em `output/sprint3/analises/frequencia_compra_duracao.png`.


**Observação para os slides da Sprint 3.** Quando um gráfico apresentar o resultado de um teste estatístico, descrever o teste no mesmo slide, junto à imagem. Informar o nome do teste, a estatística observada, o tamanho da amostra e o valor de p, incluindo a direção quando o teste for unilateral. No slide de frequência de compra e duração, identificar a correlação de Spearman com teste de permutação exato unilateral (n = 13, ρ = −0,41 e p = 0,082).


### 2026-12-05 · Análise 2 executada: cliques fora do alvo e dificuldade percebida

A proporção de cliques fora do alvo do Maze foi cruzada com a nota de dificuldade da mesma tarefa no `sprint_3.ipynb`. Os relatórios confirmam a escala de 1 (muito fácil) a 5 (muito difícil). Cada tarefa foi analisada separadamente com correlação de Spearman e teste bilateral exato por permutação. O ajuste de Holm considerou os seis testes. Configurar alergias, no cliente, apresentou associação positiva (n = 14, ρ = 0,9032, p = 0,000133 e p ajustado = 0,000799), a única com p ajustado menor que 0,05. As demais estimativas foram inconclusivas, com n de 10 a 16 pares por tarefa. O gráfico foi salvo em `output/sprint3/analises/cliques_fora_alvo_dificuldade.png`.


### 2026-12-05 · Análise 3 executada: cliques fora do alvo e comentários negativos

No `sprint_3.ipynb`, os comentários por tarefa foram codificados manualmente por um avaliador como presença ou ausência de crítica, dúvida ou dificuldade relatada. Respostas vazias ou compostas apenas por pontuação ficaram ausentes. Em cada uma das seis tarefas, foi aplicado um teste bilateral exato de permutação da soma dos postos, com ajuste de Holm. Nenhuma comparação apresentou p ajustado abaixo de 0,05 (menor p ajustado = 0,568). Em Configurar alergias, as medianas foram 39,4% (n = 4) com comentário negativo e 0% (n = 10) sem. Em Reservar e pagar, os três comentários negativos ocorreram com 0% de cliques fora do alvo. Na correção de estoque houve apenas um comentário negativo. Os resultados mostram que críticas podem aparecer mesmo quando a métrica do Maze fica em zero. O gráfico foi salvo em `output/sprint3/analises/cliques_fora_alvo_comentarios.png`.


### 2026-12-05 · Análise 4 executada: nuvens de palavras sobre a percepção geral

As três perguntas abertas de percepção geral (o que mais gostou, o que mais incomodou ou confundiu e sugestões de melhoria; blocos `[42]`, `[43]` e `[48]` no cliente e `[36]`, `[37]` e `[42]` no lojista) foram codificadas no `sprint_3.ipynb` com os mesmos critérios para os dois fluxos. Respostas vazias, de pontuação ou neutras foram excluídas, temas expressos por negação foram preservados e cada termo contou no máximo uma vez por participante. Nas figuras, o tamanho indica o número de participantes e a cor distingue o tom das menções (**positivo**, **crítica ou sugestão**, ou **misto** quando o tema aparece nos dois contextos). No cliente, 12 de 13 respondentes tiveram conteúdo avaliável (28 termos: 10 positivos, 14 críticas/sugestões e 4 mistos — **alergias**, **favoritar**, **mapa** e **fluidez**), liderados por **alergias** (4), **favoritar** (3), **filtrar** (3, positivo) e **mapa** (3), seguidos por **coração** (2, crítica), **facilidade** (2, positivo), **integração** (2, positivo) e **preço** (2, positivo). Os comentários destacaram a filtragem por alergias/validade, o mapa e a comparação de preços, além de críticas sobre não conseguir clicar no coração para favoritar sem abrir o produto, a imagem do pão e a navegação/barra de menus no navegador. No lojista, 9 de 10 respondentes tiveram conteúdo avaliável (21 termos: 9 positivos, 12 críticas/sugestões e nenhum termo misto), com **horário da oferta** (3, crítica) à frente, seguido por **código de barras** (2, positivo), **facilidade** (2, positivo) e **simplicidade** (2, positivo), refletindo elogios ao escaneamento e à fluidez do fluxo e atritos nos controles de horário, botão de finalizar, quantidade ao remover item e descrição do produto. As duas nuvens foram salvas em `output/sprint3/analises/nuvem_palavras_cliente.png` e `output/sprint3/analises/nuvem_palavras_lojista.png`, e o [notebook sprint_3.ipynb](https://colab.research.google.com/drive/1LMpIdR1oAcpaoyuURQAkLmX3-GYtwet6) foi atualizado diretamente no Google Drive com as células da análise, os gráficos incorporados e o resumo qualitativo.


### 2026-12-05 · Análise 5 executada: escore SUS adaptado (9 itens)

Nos questionários finais dos dois fluxos, foram coletados 9 dos 10 itens da escala *System Usability Scale* (SUS), nos blocos `[33]`–`[41]` do cliente (`n = 13`) e `[27]`–`[35]` do lojista (`n = 10`). Como o item 9 do SUS padrão (*“Eu me senti muito confiante usando o aplicativo”*) não constou em nenhum dos dois estudos, restaram 4 itens positivos (`#1, #3, #5, #7`) e 5 itens negativos (`#2, #4, #6, #8, #10`). Para manter a escala de 0 a 100 apesar da omissão de um item, aplicou-se o ajuste validado por Lewis & Sauro (2017; *“Can I Leave This One Out? The Effect of Dropping an Item From the SUS”*, *Journal of Usability Studies*, 13(1), 38–46), multiplicando a soma convertida dos 9 itens (0–36) por `100 / 36`. No cliente (`n = 13`), a pontuação SUS adaptada teve média **81,62**, desvio-padrão **17,07** e intervalo de confiança de 95% (*t* de Student, `gl = 12`) de **[71,31; 91,94]** (mediana 88,89; mínimo 38,89; máximo 100,00). No lojista (`n = 10`), teve média **89,72**, desvio-padrão **8,69** e intervalo de confiança de 95% (*t* de Student, `gl = 9`) de **[83,51; 95,94]** (mediana 91,67; mínimo 69,44; máximo 100,00). Os dois intervalos ficaram acima da referência histórica de 68 pontos do SUS, com a ressalva da adaptação de 9 itens, da dispersão ampliada por um escore baixo no cliente (38,89), da sobreposição parcial de participantes entre os dois estudos e do perfil majoritariamente sem vínculo comercial no lojista. O gráfico foi salvo em `output/sprint3/analises/sus_adaptado.png` e o [notebook sprint_3.ipynb](https://colab.research.google.com/drive/1LMpIdR1oAcpaoyuURQAkLmX3-GYtwet6) foi atualizado no Google Drive com as células e saídas da Análise 5.


### 2026-12-06 · Criação do repositório Git rescue-deals

Foi criado o repositório Git local `rescue-deals` reunindo os entregáveis pertinentes do projeto: `LOG_RESCUE_DEALS.md`, `apresentacao_final.pptx.pdf`, `Prototipo_depois.jpg`, `output/` (Sprint 2 e gráficos da Sprint 3), `sprint 3/` (relatórios PDF, CSVs do Maze e instruções), além de uma cópia sincronizada de `sprint_3.ipynb` do Google Drive, `README.md` e `.gitignore`. Os PDFs de aula da disciplina e as pastas ocultas temporárias de construção da Sprint 2 permaneceram fora do repositório, na pasta anterior.


### 2026-12-06 · Criação da apresentação da Sprint 3

Foi gerada a apresentação da Sprint 3 em `output/sprint3/Rescue_Deals_Sprint3_Giovani_Gabriel_Joao.pptx` (19 slides em 16:9), juntamente com sua versão exportada em PDF em `output/sprint3/Rescue_Deals_Sprint3_Giovani_Gabriel_Joao.pdf` (19 páginas em alta resolução com os links clicáveis do Figma e do Colab preservados), seguindo a identidade visual da Sprint 2 (barra superior dourada `#DDA63A`, verde-floresta `#0E4B2B`/`#176B3A`, cards suaves `#FFF4D9`/`#E8F3EB`/`#F1F3F1`, fonte Arial e textos curtos) e cobrindo os itens de `sprint 3/instructions_sprint3.txt`: recapitulação da proposta, protocolo e limitações do teste no Maze, hipóteses e variáveis (VI e VD), perfil da amostra e conclusão por dispositivo, resultados quantitativos por tarefa, Análises 1 a 5 (incluindo o SUS adaptado de 9 itens com citação a Lewis & Sauro, 2017), nuvens de palavras por tom, cinco slides de redesign comparando **Antes × Depois** com explicação das alterações, discussão de acertos/problemas e links clicáveis para o protótipo final no Figma e o notebook no Colab. No slide 13 (*Favoritar diretamente na vitrine*), o espaço **Depois** da vitrine com o coração preenchido foi deixado reservado em branco para inserção posterior da captura.


### 2026-12-06 · Comparações visuais do redesign nos slides

Foram atualizados os slides 13 a 17 da apresentação da Sprint 3 e o PDF correspondente. As comparações reúnem a vitrine com o coração selecionado, os seletores de horário e calendário, a edição de quantidade, a descrição do produto nos dois fluxos e as mensagens de compra. As versões anteriores vieram do Maze, da Sprint 2 e das capturas já incorporadas na apresentação. O coração preenchido foi reconstituído sobre a vitrine com a camada e a posição do Figma. Na oferta esgotada, a versão anterior é representada pelo trecho do texto registrado. As cinco comparações estão em `output/sprint3/prototipos/comparacoes`.

Os seis rascunhos do ChatGPT foram copiados para a pasta local output/sprint3/prototipos/rascunhos.


### 2026-12-06 · Revisão visual da apresentação da Sprint 3

As versões PPTX e PDF foram atualizadas para 20 slides. Os perfis de cliente e lojista ganharam slides próprios, os gráficos inferenciais e de SUS receberam mais espaço, e a conclusão por dispositivo foi consolidada em uma comparação por fluxo. As telas de antes foram exportadas do Figma com a versão anterior ao redesign ativa, sem os mapas de toque do Maze, e gravadas em output/sprint3/prototipos/antes_figma. As cinco galerias foram substituídas, incluindo a captura da mensagem original de oferta esgotada. As telas posteriores foram reaproveitadas da revisão anterior, e o estado de favorito continua identificado como reconstituição. O PDF foi renderizado a 288 dpi e mantém os links do slide final.


### 2026-12-06 · Novas capturas do Figma e gráficos em resolução ampliada

O PowerPoint e o PDF receberam 13 novas figuras. Oito gráficos foram renderizados novamente a partir do notebook em 3×, com fontes e marcas calculadas na resolução final. As cinco comparações foram atualizadas com capturas da versão atual do Figma, reunidas em output/sprint3/prototipos/depois_figma. A descrição do produto no cliente e no lojista e os detalhes do estoque foram exportados em 2×. A comparação da descrição mostra a linha recolhida no cliente e o campo de cadastro no lojista. O estado do coração preenchido é uma reconstituição sobre a captura atual. O PDF mantém as 20 páginas e os três links.


### Revisão dos slides de contexto, protocolo, hipóteses e encerramento

A apresentação passou a ter 22 slides. O contexto mantém Cliente, Loja e o fluxo. O protocolo registra perfil demográfico nos dois fluxos. O slide de hipóteses indica a variável explicativa e o desfecho de cada teste, com dispositivo e sistema operacional descritos na análise de conclusão. A comparação de horário e data mostra as telas completas com os painéis capturados no Figma sobre a tela de disponibilidade. A seção de discussão foi revisada, e os links de materiais receberam os ícones de Figma e Colab. Os slides finais registram o uso de GPT-6.2 Sol e Antigravity (modelo Neon, modo Orchestrate), fazem referência ao GitHub e ao log e dão passagem à demonstração ao vivo do Figma.


### 2026-12-06 — Revisão da análise da H3

A H3 passou a usar a taxa de cliques fora do alvo em cada tarefa como variável explicativa e a presença de comentário negativo (sim/não) como desfecho. A análise anterior foi substituída por correlação de Spearman com permutação bilateral exata e ajuste de Holm para seis testes. As seis tarefas tiveram resultados inconclusivos (menor p ajustado = 0,568). A codificação considera comentários com crítica, dúvida durante a tarefa, obstáculo ou relato de não conclusão.

O notebook sprint_3.ipynb foi atualizado no Colab e no projeto. O slide 4 apresenta a direção da hipótese e o slide 11 traz o critério de codificação, o método e os gráficos atualizados por tarefa. O PNG foi salvo em output/sprint3/analises/cliques_fora_alvo_comentarios.png.


### 2026-12-06 — Critérios de codificação nos slides

O slide 11 passou a apresentar o critério de comentário negativo no rodapé, junto do teste da H3. O slide 13 apresenta os critérios qualitativos da nuvem de palavras. Elogio valoriza um aspecto, crítica aponta um problema e sugestão propõe uma melhoria. A legenda da nuvem agrupa críticas e sugestões na mesma cor.


### 2026-12-06 — Método de codificação nas notas da apresentação

Os rodapés dos slides 11 e 13 foram padronizados em 14 pt. O slide da nuvem passou a registrar que a codificação foi manual, por tema e pelo contexto das respostas abertas, sem usar notas ou o campo de sentimento do Maze. Críticas e sugestões receberam a mesma classificação para fins de visualização. Temas com menções de elogio e de crítica ou sugestão receberam a cor dourada.


### 2026-12-06 — Trechos das respostas abertas do Maze

Um novo slide foi inserido logo após a nuvem de palavras. O slide 14 reúne seis trechos conferidos nos CSVs, três de cada fluxo. No cliente, há uma crítica sobre o mapa e duas menções sobre favoritar, um elogio e uma sugestão. No lojista, há uma crítica ao horário da oferta e elogios ao código de barras e à simplicidade. O PowerPoint e o PDF passaram a ter 23 páginas.


### 2026-12-07 — Redesign heurístico a partir das avaliações de Allan e André

A revisão considerou 15 problemas relatados pelos colegas, 7 no fluxo do cliente e 8 no do lojista. A primeira rodada se concentrou nos sete itens de alta prioridade do [contexto do redesign](https://chatgpt.com/library?file_id=libfile_bf7cdcae55d48191ba158d7870f86b4b&account_id=personal).

| Item | Alteração inicial | Limite observado |
|---|---|---|
| 1. Restrições nas vitrines | O filtro de leite passou a ocultar iogurte e muçarela nas duas vitrines do Mercado do Bairro (C08 e C16). Foi adicionado um estado de incompatibilidade em Favoritos, depois substituído pelo fluxo de confirmação descrito abaixo. | Leite é o único filtro interativo. A busca livre e os demais alergênicos não foram simulados integralmente. |
| 2. Endereço e rota | Endereços foram inseridos no checkout, na confirmação e no pedido em andamento. A ação “Ver rota no mapa” abre C26 ou C27. | As rotas são ilustrativas. O endereço do Hortifrúti Bom Preço é fictício e está identificado como exemplo. |
| 3. Horário da loja | C07 passou a mostrar “Aberto até”. O Hortifrúti Bom Preço ficou com fechamento às 21h, alinhado à janela de retirada. | Usar 21h no Hortifrúti foi uma decisão de design para compatibilizar os horários do protótipo. |
| 4. Estoque antes do pagamento | C03 e C19 informam a verificação de estoque antes da cobrança. C25 avisa que a oferta esgotou e informa que nenhuma cobrança foi realizada. | O pão usa a variável de estoque do lojista. O esgotamento da banana depende de variável própria e precisa de teste específico. Estoque e pagamento são simulados no Figma. |
| 5. Confirmação de rótulos | A tela 10c pede confirmação quando o lojista tenta avançar sem rótulos. Com algum rótulo marcado, o fluxo segue para disponibilidade. | As variáveis e os estados visuais da seleção precisam de validação ao limpar e voltar de telas. |
| 6. Preferências e restrições | O primeiro redesign separou alergias e restrições da opção de orgânicos. A revisão posterior removeu a seção de preferências e simplificou essa tela. | Leite é a opção funcional nesta versão. |
| 7. Descarte da edição | A tela 09b confirma a saída quando a descrição em edição difere do rascunho. A seta volta diretamente quando a descrição está igual. | A detecção comprovada cobre a descrição. O X conserva a confirmação de saída do cadastro e ainda requer teste de navegação. |

Os itens intermediários e opcionais continuam no backlog: desfazer exclusão do carrinho, ajuda com pedido, destaque do campo em edição, ação de adicionar produto no estado vazio de Minha loja, diferenciação de placeholders, gestão de pedidos e edição do perfil do lojista. A correção de texto na leitura do código de barras já existia antes desta rodada.

### 2026-12-07 — Banner de restrição na vitrine do Mercado do Bairro

A proposta 18 foi apresentada para aprovação. Após a aprovação, C08 e C16 passaram a usar o mesmo banner da tela inicial, com o rótulo “Contém leite” e a ação “Editar”, acima de “Ofertas de hoje”. O banner aparece com a restrição ao leite ativa. A posição da lista com o filtro desativado foi conferida visualmente. [C08](https://www.figma.com/design/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals?node-id=67-985) · [C16](https://www.figma.com/design/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals?node-id=102-992)

### 2026-12-07 — Arquivo e capturas para comparação

Com autorização, a cópia editável do protótipo antigo foi removida da página de arquivo. Antes da remoção, foram verificados os vínculos de navegação e de componentes a partir da página principal e de Designs novos. A seção antiga ficou com 15 prints das telas alteradas. O print anterior do perfil do cliente elevou o total a 16. As rotas 11 e 12 foram criadas no redesign e aparecem apenas na versão posterior.

Designs novos recebeu as capturas numeradas do estado atualizado. A seção atual tem 18 prints, incluindo o perfil 19 e o diálogo 20, que entrou no lugar do print obsoleto de Favoritos 17. Capturas de estados condicionais foram produzidas em cópias temporárias para preservar as variáveis do protótipo. Os prints são de telas completas de 390 × 844 px, exportados em 2× no Figma. A transferência à pasta do Drive não foi confirmada. [Capturas de antes](https://www.figma.com/design/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals?node-id=764-1580) · [Capturas de depois](https://www.figma.com/design/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals?node-id=767-1157)

### 2026-12-07 — Simplificação das restrições alimentares

Os dois estados da tela C12 e o acesso pelo perfil passaram a usar “Restrições alimentares”. A seção de preferências e a opção de orgânicos foram removidas. Os quatro rótulos restantes são leite, glúten, nozes e alto em açúcares. A interface informa que somente o filtro de leite está disponível no protótipo. O botão passou a dizer “Salvar restrições”. Foram atualizadas as capturas 01 e 02 e registrado o antes e depois do perfil como tela 19. [Tela de restrições](https://www.figma.com/design/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals?node-id=68-1041) · [Perfil atualizado](https://www.figma.com/design/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals?node-id=770-945)

### 2026-12-07 — Confirmação de remoção de favoritos com leite

Ao salvar a restrição ao leite, o fluxo confere as variáveis de iogurte e muçarela. Se algum estiver favoritado, C28 abre a confirmação. “Salvar e remover” ativa a restrição, desfavorita apenas os itens com leite e recalcula o estado vazio de Favoritos. “Cancelar” retorna à edição sem gravar mudanças. Sem favorito incompatível, o salvamento segue direto. O aviso anterior de oferta ocultada foi retirado das duas ofertas e sua captura foi substituída pela tela 20. Foi conferida a aparência e simulada a lógica das 64 combinações dos seis favoritos. O teste interativo ponta a ponta continua pendente. [Diálogo C28](https://www.figma.com/design/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals?node-id=775-839) · [Captura 20](https://www.figma.com/design/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals?node-id=775-888)

### 2026-12-07 — Texto da confirmação de rótulos

A confirmação do lojista agora mostra “Nenhum rótulo adicionado. Deseja continuar?”. Foram preservadas as ações “Continuar” e “Revisar rótulos”. A captura 13 foi substituída pela nova versão. [Captura 13](https://www.figma.com/design/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals?node-id=767-1170)

### 2026-12-07 — Acompanhamento do redesign

As próximas alterações de design ou de interação devem ser registradas neste histórico junto com a tela afetada, as capturas atualizadas e a validação realizada ou pendente.

Validações pendentes no modo de apresentação do Figma:

- Ativar e desativar a restrição ao leite nas vitrines e percorrer Favoritos com iogurte, muçarela e produtos compatíveis. Conferir cancelamento, confirmação, corações e estado vazio.
- Percorrer checkout normal e indisponível de pão e banana. Conferir os endereços, horários e a navegação das rotas ilustrativas.
- Testar seleção vazia e não vazia de rótulos, limpeza da seleção, retorno e retomada do cadastro.
- Testar o retorno da edição com e sem alteração de descrição, as duas ações do diálogo de descarte e o X de saída.
- Conferir os percursos da Sprint 3 usados na avaliação do Maze após o redesign.


### 2026-12-07 — Favoritos sincronizados entre a tela inicial e o Mercado do Bairro

Os corações do pão de forma, do iogurte natural e da muçarela fatiada passaram a usar as mesmas ações e variáveis da tela inicial nas duas versões da vitrine do Mercado do Bairro, C08 e C16. Marcar ou desmarcar um produto altera o estado compartilhado com a lista de Favoritos e recalcula o estado vazio. O coração do pão na loja passou a refletir esse estado. Com a restrição ao leite ativa, os controles do iogurte e da muçarela somem com os respectivos cards. A confirmação de remoção de favoritos com leite continua usando as mesmas variáveis.

As capturas 15 e 16 foram atualizadas em Designs novos. Foram conferidos os vínculos dos seis botões, os estados visuais no Figma e 192 combinações na simulação da lógica de alternância. O teste de navegação interativa entre a inicial, a loja e Favoritos permanece pendente. [Capturas atualizadas](https://www.figma.com/design/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals?node-id=767-1157)


### 2026-12-07 — Exemplos do redesign heurístico nos slides da Sprint 3

Foram inseridos quatro slides após o slide 19, com uma abertura que apresenta o bloco como seleção de exemplos dos sete problemas priorizados. Os slides 20 a 23 mostram restrições alimentares na vitrine, favoritos sincronizados e confirmação de remoção, verificação de estoque antes do pagamento e confirmações no fluxo do lojista. Foram usadas 14 capturas individuais do Figma. No exemplo de favoritos, o iogurte marcado foi capturado em cópias temporárias da inicial e do Mercado do Bairro.

A discussão passou ao slide 24 e inclui os problemas tratados após o Maze e a avaliação heurística, as limitações do estudo e as pendências do protótipo. O PowerPoint e o PDF passaram a ter 27 slides. Foi conferida a leitura no LibreOffice Impress, a sequência dos slides e a preservação dos links do PDF.


### 2026-12-07 — Discussão reorganizada e slide de ideias em aberto

O slide 24 passou a apresentar os achados positivos do Maze, as limitações da avaliação e os problemas tratados no redesign, nessa ordem. O slide 25 reúne cinco propostas para evoluir o protótipo: desfazer remoção do carrinho, ajuda no pedido, ações e mudanças de status no painel do lojista, expansão dos filtros alimentares e fluxo de pedido por delivery, do endereço ao acompanhamento. O PowerPoint e o PDF passaram a ter 28 slides.


### 2026-12-07 — Caracterização da amostra e conclusão das hipóteses

O slide 05 caracteriza em texto os participantes dos dois fluxos, com total de sessões consentidas e concluídas, faixa etária, frequência de compra online no cliente, vínculo com estabelecimentos alimentícios no lojista e sobreposição de participantes. Os gráficos de perfil seguem na apresentação. O slide 13 sintetiza H1 e H3 como inconclusivas e destaca a evidência de H2 em Configurar alergias. A apresentação passou a ter 30 slides, conferidos no LibreOffice Impress, com os links preservados no PDF.
