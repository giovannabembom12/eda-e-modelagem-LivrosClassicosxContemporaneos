# Storytelling com dados — Grupo

## 1. Identificação

- Membros:
  - Benjamim Isaac Ribeiro Lima (matrícula: 22553172)
  - Giovanna Bembom da Silva Bandeira (matrícula: 22552793)
  - Manfred Lima Veiga (matrícula: 22552130)
  - Maria Flach da Costa (matrícula: 22551143)
- Tema da base: livros de literatura anunciados na Estante Virtual, com dados do Google Books: o que diferencia os mais vendidos dos demais.
- Houve ampliação da base? Sim. Sem nova coleta: a correção do cruzamento entre as duas fontes recuperou registros já coletados (de 489 para 596 livros; mais vendidos de 56 para 87). Após o tratamento ficaram 595 livros e 86 mais vendidos.
- Link do vídeo (não listado): Ainda não publicado - Esse é o relatório parcial.

## 2. Pergunta, persona e Big Idea

- **Pergunta norteadora:** O que diferencia os livros que aparecem em "mais vendidos" na Estante Virtual dos demais títulos de literatura?
- **Persona:** Helena, dona de uma livraria ou sebo que também vende online. Precisa decidir o que colocar na vitrine e no estoque do mês e não tem tempo para ler relatórios.
- **Big Idea (uma frase):** "Entre os livros da Estante Virtual, ser lançamento recente (2023 em diante) é o sinal mais forte de aparecer entre os mais vendidos, mas o topo tem duas faces: lançamentos e livros consagrados em edição curta. Páginas e gênero, sozinhos, distinguem pouco."
- **ABT:**
  - **E** os livros anteriores a 2020 são a grande maioria da base (cerca de 82%),
  - **MAS** entre os mais vendidos os de 2020 em diante são 53% (contra cerca de 12% nos demais títulos), e entre os lançamentos de 2023 em diante 71% estão no topo,
  - **PORTANTO** vale saber o que, além do ano, separa os livros que chegam ao topo.

## 3. Storyboard

| # | Tempo | Ato | O que é dito (resumo) | Gráfico | Origem |
|---|---|---|---|---|---|
| 1 | 0:00–0:30 | Gancho | Helena precisa montar a vitrine. De 595 livros analisados, 7 em cada 10 lançados de 2023 em diante estão nos mais vendidos, contra 1 em cada 20 dos lançados de 2000 a 2014. O ano decide tudo? | 07: percentual de mais vendidos por ano de publicação | 01_eda.ipynb, célula 51 (figures/07_faixa.png) |
| 2 | 0:30–1:30 | Contexto | Só 86 dos 595 livros (14,5%) são mais vendidos. 82% da base é anterior a 2020 e o livro típico é de 2013. | 01: distribuição do alvo; 02: livros por ano | 01_eda.ipynb, células 37 e 39 (figures/01_alvo.png, 02_ano.png) |
| 3 | 1:30–2:50 | Tensão | 53% dos mais vendidos são de 2020 em diante, contra 12% dos demais. Porém, 40 dos 86 são anteriores a 2020 e curtos (mediana de 193 páginas, contra 285 nos outros antigos). O topo tem duas faces. | 06: proporção de livros de 2020 em diante; 08: páginas por período | 01_eda.ipynb, células 49 e 53 (figures/06_abt.png, 08_paginas.png) |
| 4 | 2:50–4:20 | Resolução | O modelo acha os mais vendidos cerca de 4 vezes melhor que o acaso. O ano é o que mais pesa. Preço e exemplares novos ficaram de fora por serem consequência de vender bem. | 11 a 14: matriz de confusão, comparação dos modelos, teste de variáveis e importância | 02_modelagem.ipynb, células 32 a 35 (figures/11 a 14) |
| 5 | 5:00–5:20 | Desfecho | Montar duas vitrines: lançamentos recentes e consagrados em edição curta. Usar como ponto de partida, porque o modelo mostra associação e não causa. | 15: taxa de mais vendidos por grupo (ano e tamanho) | 02_modelagem.ipynb, célula 36 (figures/15_agrupamento.png) |

Células numeradas a partir de 1, contando também as de texto.

## 4. Resultado e limitações

**Modelo que foi para o vídeo e por quê:** random forest. Ele erra menos que a regressão logística ao apontar candidatos (precisão de 0,53 contra 0,38), tem a maior PR-AUC (0,60) e mostra com clareza o que pesa. As features principais são ano de publicação, páginas, gênero e avaliações.

| Modelo | PR-AUC | ROC-AUC | F1 | Recall | Precisão |
|---|---|---|---|---|---|
| Baseline (sorteio) | 0,15 | 0,52 | 0,18 | 0,17 | 0,18 |
| Regressão logística | 0,54 | 0,81 | 0,48 | 0,68 | 0,38 |
| Random forest | 0,60 | 0,82 | 0,52 | 0,53 | 0,53 |

**Resultado em linguagem leiga:**

- Só 86 dos 595 livros (14,5%) estão na lista. Um modelo que respondesse "não" para todos acertaria 85% das vezes sem aprender nada, por isso a acurácia não serve sozinha.
- De cada 10 livros que o random forest indica como candidatos ao topo, cerca de 5 realmente estão lá. Dos que de fato estão no topo, ele encontra cerca de 5 em cada 10. No sorteio, o acerto seria de 1 ou 2 em cada 10.
- A regressão logística encontra mais mais vendidos (cerca de 7 em cada 10), mas só cerca de 4 em cada 10 indicações acertam.
- O ano de publicação é o que mais pesa. Gênero, páginas e quantidade de avaliações pesam bem menos.
- Sem o ano, a PR-AUC cai de 0,60 para 0,29. Com preço e "tem exemplar novo", sobe para 0,84, mas essas variáveis provavelmente refletem o próprio sucesso de vendas e por isso ficaram de fora.

Os números da tabela são médias da validação cruzada repetida; a matriz de confusão usa uma única divisão em 5 partes, por isso pode diferir um pouco.

**Limitações:**

- O modelo mostra associação, não causa: o ano ajuda a separar os livros, mas não significa que o ano faça um livro vender.
- "Mais vendidos" é uma lista copiada do site, não uma medida de vendas.
- Há apenas 86 exemplos positivos, e os números podem variar conforme a data da coleta.
- O modelo não conhece autor, adaptação para série nem leitura obrigatória na escola. Por isso deixa passar livros como *A sombra do vento* e *O conto da aia* e indica lançamentos que não decolaram.

## 5. Contribuições individuais

| Membro | O que fez |
|---|---|
| Benjamim Isaac Ribeiro Lima | Revisão dos notebooks. Rodou a versão definitiva. Gravação e edição do vídeo. |
| Giovanna Bembom da Silva Bandeira | Escrita do relatório e revisão dos resultados e do storyboard. Slides para o vídeo. Revisão do dataset card. Retirada do /content/drive/.... Versão final dos notebooks. |
| Manfred Lima Veiga | Revisão dos notebooks e rascunho dos resultados e storyboard. Revisão do dataset card.|
| Maria Flach da Costa | Criação dos notebooks. Revisão do dataset card.|

Narração do vídeo: Benjamim Isaac Ribeiro Lima
