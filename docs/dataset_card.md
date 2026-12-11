# Dataset Card

Universidade Federal do Amazonas (UFAM) - Instituto de Computação  
Ciência de Dados (2026/2) - Trabalho final: Storytelling com dados

## A.1 Identificação

- **Nome da base:** `impacto_booktok_editorial`
- **Grupo/integrantes:**
  - Benjamim Isaac Ribeiro Lima;
  - Giovanna Bembom da Silva Bandeira;
  - Manfred Lima Veiga;
  - Maria Flach da Costa.
- **Tema:** A base cobre o impacto do perfil de leitura contemporâneo (fenômeno BookTok, após 2020) no mercado editorial, comparando características físicas (número de páginas) e econômicas (preços) entre obras recentes e clássicos literários. Busca-se avaliar livros lançados após o fenômeno BookTok em comparação aos lançamentos anteriores.
- **Pergunta motivadora:** Considerando a mudança no perfil do leitor nas últimas décadas impulsionada por tendências digitais, os livros publicados recentemente são mais curtos e exigem descontos maiores para alcançar o topo de vendas e boas avaliações em comparação aos clássicos antigos? O que os dados integrados entre metadados de catálogos e e-commerce revelam sobre a relação entre extensão da obra, estratégias de precificação e recepção do público?
- **Pergunta norteadora:** O que diferencia os livros que aparecem em "mais vendidos" na Estante Virtual dos demais títulos da literatura?
- **Data da coleta:** entre 12/09/2026 e 18/09/2026.

## A.2 Ampliação da Base

Após a primeira entrega, a base de 489 registros foi considerada muito pequena. Para a ampliação **não foi realizada uma nova coleta**: não foi feita nenhuma raspagem ou nova consulta à API, mantendo-se a data de coleta de 12/09/2026 até 18/09/2026.

A ampliação consistiu em recuperar registros já coletados que o pipeline original descartava no cruzamento de dados devido à chave de junção. Com a chave em camadas:

| Métrica | Antes | Depois da junção | Após o tratamento |
|---|---|---|---|
| Registros totais | 489 | 596 | 595 |
| Dados positivos (`mais_vendidos`) | 56 | 87 | 86 |

## A.3 Fontes e proveniência

### Fonte 1: Estante Virtual

- **Nome e URL:** Estante Virtual (https://www.estantevirtual.com.br)
- **Listagens:** `/lst/mais-vendidos`, `/literatura-brasileira`, `/literatura-estrangeira`
- **Método:** Web scraping com BeautifulSoup sobre HTML estático. Coleta paginada das três categorias de listagem (até 10 páginas por categoria, ou até a página vir vazia ou repetir conteúdo), extraindo os cards de produto (seletor `div.product-item`). Para cada produto, uma segunda requisição acessa a página individual do livro para extrair o ISBN.
- **Licença/termos:** Não há licença aberta de dados publicada pelo site; o uso é regido pelos Termos de Uso, voltados à intermediação de compra e venda entre pessoas usuárias. O `robots.txt` foi verificado antes da coleta: as URLs de busca e listagem utilizadas retornaram `"Permitido: True"`, pois as regras de `Disallow` encontradas referem-se a endpoints internos, não às páginas usadas. Diante da ausência de política de dados abertos, o uso foi deliberadamente limitado a: volume pequeno e espaçado de requisições (pausa de 1s, teto de 10 páginas/categoria), identificação clara do agente coletor no `User-Agent`, e finalidade estritamente acadêmica, sem redistribuição comercial.

### Fonte 2: Google Books API

- **Nome e URL:** Google Books API (https://www.googleapis.com/books/v1/volumes)
- **Método:** API pública autenticada por chave (parâmetro `key`). Uma consulta por título único identificado no scraping. Entre os 10 primeiros resultados de cada busca, consideram-se os que contêm o título pesquisado em título + subtítulo e, entre eles, escolhe-se o de maior número de avaliações; se nenhum contiver o título, usa-se o primeiro resultado. O processo contou com tratamento de erros de rede, códigos HTTP diferentes de 200, ausência de resultados, e retry/backoff exponencial para os códigos 429 (limite de requisições) e 503.
- **Licença/termos:** Regida pelos Termos de Serviço das APIs do Google e pelas condições específicas da Books API, que permitem consulta programática a metadados bibliográficos (título, autores, ano, páginas, categorias, avaliações, identificadores) para fins de consulta e exibição. Os metadados retornados são dados fatuais sobre as obras. A coleta usou uma chave de API própria (não publicada no notebook/repositório), pausas entre requisições e um número finito de consultas (uma por título único), com uso estritamente acadêmico e sem redistribuição dos dados brutos da API fora do escopo da disciplina.

### Chave de integração

O cruzamento entre os anúncios da Estante Virtual e os registros do Google Books foi feito em três camadas, tentadas nesta ordem. Cada linha recebe, na coluna `metodo_join`, o critério que a casou, permitindo auditar a qualidade do cruzamento:

1. **ISBN (Chave primária):** ISBN normalizado (apenas dígitos e `"X"`, maiúsculo, sem hífens ou espaços). Quando o Google Books traz apenas ISBN-10, ele é convertido para ISBN-13.
2. **Título + autor:** Para os registros sem par por ISBN, casa-se o título limpo (em minúsculas, sem acentos nem pontuação, e cortado antes de subtítulo, edição ou parênteses, como em `"(Nova edição)"` ou `"- Edição de bolso"`) com o autor, comparado como conjunto de palavras, sem importar a ordem. Basta uma palavra do nome em comum, de modo que `"Yarros, Rebecca"` e `"Rebecca Yarros"` sejam equivalentes.
3. **Só o título:** Quando o autor está ausente em um dos lados (por exemplo, `"Nao cadastrado"`) e existe um único candidato com aquele título, o registro é casado apenas pelo título. Por ser o critério mais permissivo, esses casos foram conferidos manualmente.

A normalização foi aplicada apenas às colunas auxiliares de chave (`isbn_chave` e `tit_chave`); as colunas originais de título e autor permaneceram intactas. Ao final, mantém-se uma linha por obra: quando a mesma obra aparece em várias edições, fica uma só, com prioridade para a categoria `mais_vendidos`.

O ISBN puro foi evitado como única chave porque cada edição possui o seu: lançamentos recentes costumam ter poucas edições, enquanto clássicos (como *Orgulho e Preconceito*) têm dezenas. Casar apenas por ISBN restringiria a comparação a uma edição específica e perderia obras cujo ISBN difere entre as duas fontes (na base atual, apenas 74 registros casam por ISBN).

**Resultado:** Dos anúncios coletados, 596 foram integrados: 74 por ISBN, 518 por título + autor e 4 só por título. Após o tratamento (remoção de um box que escapou do filtro de ruído), a base analítica final possui **595 linhas**. A versão anterior, com chave baseada no primeiro autor como texto, integrava 489 linhas; a mudança de critério recuperou 107 registros, incluindo 31 livros da lista de mais vendidos.

## A.4 Dicionário de variáveis

A tabela abaixo descreve as variáveis da base tratada final (`data/processed/df_tratado.parquet`), incluindo colunas de apoio ao processo de integração e colunas derivadas na limpeza.

| Variável | Tipo | Descrição | Unidade |
|---|---|---|---|
| `titulo` | texto | Título do livro como aparece no anúncio da Estante Virtual (pode incluir subtítulo ou edição). | — |
| `autor` | texto | Autor(es) como aparece no anúncio. Vários autores separados por `;` ou `,`; `'Nao cadastrado'` quando ausente. | — |
| `url_livro` | texto | Caminho (relativo) da página do livro na Estante Virtual. | — |
| `preco_a_partir` | texto | Menor preço anunciado para o título, no formato `'R$ 10,00'`. Mistura exemplares novos e usados. | R\$ (texto) |
| `condicao` | texto | Quantidade de ofertas e tipo, como `'1.076 usados'` ou `'80 novos'`. O ponto é separador de milhar. | contagem + tipo |
| `data_code` | texto | Código único do anúncio na Estante Virtual (identificador de linha). | — |
| `descricao` | texto | Sinopse do anúncio, truncada em cerca de 400 caracteres. | caracteres |
| `ISBN` | texto | ISBN-13 da edição do anúncio na Estante Virtual (só dígitos). É o ISBN da edição anunciada, que pode diferir do `isbn_13` do Google Books. | — |
| `pagina_origem` | texto | Número da página da lista de onde o anúncio foi raspado (1 a 10). Artefato da coleta, não é característica do livro. | nº da página |
| `categoria_origem` | categórica | Lista de origem do anúncio: `mais_vendidos`, `literatura_brasileira` ou `literatura_estrangeira`. Define o alvo (`mais_vendidos`). É uma lista da raspagem, não vendas medidas. | — |
| `grupo` | categórica | Classificação temporal herdada do CSV bruto consolidado da Estante Virtual; não é recalculada no tratamento. Para o corte temporal, as análises usam `pos_2020`. | — |
| `ano_estante` | número | Ano de publicação informado na Estante Virtual, convertido para número. | ano |
| `titulo_api` | texto | Título do registro devolvido pelo Google Books. | — |
| `subtitulo_api` | texto | Subtítulo do registro no Google Books. | — |
| `autores` | texto | Autor(es) no Google Books, separados por vírgula. Ausente em alguns registros. | — |
| `ano_google` | número | Ano de publicação no Google Books (extraído de `publishedDate`). | ano |
| `paginas` | número | Número de páginas segundo o Google Books. Valores 0 foram convertidos em ausentes; há valores baixos suspeitos (14 e 28 páginas). | páginas |
| `categorias` | texto | Categorias do Google Books, separadas por vírgula (ex.: `Fiction`, `Self-Help`). | — |
| `avaliacao_media` | número | Nota média dos leitores no Google Books, de 1 a 5. Presente em cerca de 20% dos livros. | nota (1 a 5) |
| `quantidade_avaliacoes` | número | Número de avaliações que geraram a nota média. | contagem |
| `isbn_13` | texto | ISBN-13 do registro do Google Books (converte ISBN-10 quando necessário). | — |
| `dominio_publico` | booleana | Se o registro é de domínio público segundo o Google Books. | — |
| `isbn_chave` | texto | ISBN normalizado (só dígitos e `'X'`, maiúsculo) derivado do `isbn_13` do Google Books, usado na junção. Texto vazio quando não há ISBN. | — |
| `tit_chave` | texto | Título limpo usado na junção: minúsculas, sem acentos nem pontuação, cortado antes de subtítulo, edição ou parênteses. | — |
| `metodo_join` | categórica | Critério que casou o anúncio com o registro do Google: `isbn`, `titulo_autor` ou `titulo_sem_autor`. | — |
| `ano_final` | número | Menor valor entre `ano_google` e `ano_estante` (ano de publicação adotado nas análises). | ano |
| `mais_vendidos` | binária $(0/1)$ | **Alvo:** $1$ se `categoria_origem` é `mais_vendidos`, $0$ caso contrário. | — |
| `pos_2020` | binária $(0/1)$ | $1$ se `ano_final` $\ge 2020$, $0$ se anterior. Ausente quando não há ano. | — |
| `preco` | número | Preço mínimo anunciado, convertido do texto de `preco_a_partir`. Consequência do alvo, fora do modelo principal. | R\$ |
| `preco_no_piso` | binária $(0/1)$ | $1$ se `preco` é exatamente R\$ 10,00 (valor mais comum, piso praticado). Consequência do alvo. | — |
| `qtd_ofertas` | número | Quantidade de ofertas, extraída de `condicao` (ponto de milhar removido). | ofertas |
| `tem_novos` | binária $(0/1)$ | $1$ se `condicao` indica exemplares novos, $0$ se só usados. Consequência do alvo, fora do modelo principal. | — |
| `tem_avaliacao` | binária $(0/1)$ | $1$ se o livro tem avaliação no Google Books (`quantidade_avaliacoes` preenchida). | — |
| `genero_google` | categórica | Primeira categoria do Google Books; categorias com menos de 10 livros agrupadas em `'Outros'`; ausentes como `'Sem categoria'`. | — |

> **Nota sobre colunas auxiliares:** `isbn_chave`, `tit_chave` e `metodo_join` são metadados técnicos da junção. A coluna `faixa_ano`, usada na modelagem (`até 1999`, `2000–09`, `2010–14`, `2015–19`, `2020–22`, `2023+` e sem ano), é criada em memória e não está salva na base tratada.

## A.5 Volume e granularidade

- **Número de linhas/colunas:** 595 linhas e 34 colunas na base tratada final (`data/processed/df_tratado.parquet`), das quais 86 (14,5%) são `mais_vendidos`.
- **O que representa uma linha:** Uma obra (uma linha por título limpo): um anúncio da Estante Virtual, identificado por `data_code`, casado com um registro de metadados da Google Books API. Quando havia várias edições, manteve-se uma, com prioridade para `mais_vendidos`.
- **Cobertura:** Livros ofertados nas categorias `"mais vendidos"`, `"literatura brasileira"` e `"literatura estrangeira"` do site Estante Virtual. As obras cobrem publicações desde 1886 até 2026 (incluindo lançamentos futuros já anunciados no catálogo), com concentração maior em títulos contemporâneos e clássicos de grande circulação em língua portuguesa.

## A.6 Limitações e decisões

### Dados descartados

- As colunas `sku` e `paginas_anuncio` (100% vazias), `possivel_combo` (valor único), `ano` (repetia `ano_estante`) e `titulo_buscado` (repetia `titulo`) foram removidas.
- Após o join, 25 edições repetidas da mesma obra foram removidas (de 672 registros do Google Books carregados, a junção resultou em 596 obras).
- No tratamento, 1 box que escapou do filtro de ruído (*Box - Amores Improváveis*) foi removido (596 → 595 linhas; 87 → 86 positivos).
- Da lista de 995 anúncios únicos coletados no scraping, apenas 908 títulos únicos (após remoção de combos/kits e ruído de nomenclatura como `"vol. X"`, `"box"`, `"edição especial"`) foram efetivamente consultados na API.

### Lacunas conhecidas

- Em relação à API, a preferência pelo resultado com mais avaliações favorece edições mais populares ou consolidadas. Isso pode introduzir viés no ano da edição retornada (`ano_google`), registrando reimpressões em vez do lançamento original.
- `avaliacao_media` e `quantidade_avaliacoes` estão ausentes em 473 dos 595 registros ($\approx 80\%$); a cobertura de avaliações da Google Books API é bem mais esparsa que a de e-commerces especializados.
- `subtitulo_api` está ausente em 479 registros (obras sem subtítulo) e `categorias` em 86.
- O ISBN-13 do Google Books (`isbn_13`) está ausente em 75 registros, incluindo casos de obras em domínio público (ex.: *Dom Casmurro*), cujas edições digitais/gratuitas frequentemente não têm ISBN formal cadastrado.
- O ano de publicação pode divergir entre as fontes e há ausências (118 em `ano_estante`, 7 em `ano_google`), o que motivou `ano_final`, ausente em apenas 3 registros. Como é o menor dos dois anos, pode misturar edição e obra original.
- `paginas` está ausente em 23 registros (20 eram zeros e 3 não tinham dado).
- `mais_vendidos` é uma lista de raspagem, não vendas medidas. A lista tem 124 itens, dos quais 86 estão na base final, e a classe é desbalanceada (14,5%).
- Cerca de 17 títulos com autor `"Nao cadastrado"` ficaram fora porque a consulta à API falhou.
- A base não tem variáveis como editora, marketing ou preço de capa.

### Decisões de limpeza relevantes

- **Seleção na API:** Entre os 10 primeiros resultados cujo título contém o termo buscado, selecionou-se o de maior `ratingsCount`; sem correspondência, o primeiro resultado.
- **Preços e valores estruturais:** `preco_a_partir` foi convertido para número (`preco`), e `condicao` foi separada em `qtd_ofertas` e `tem_novos`. Páginas iguais a zero viraram ausentes. Avaliações ausentes permanecem ausentes na base tratada, acompanhadas de `tem_avaliacao`; apenas na modelagem `quantidade_avaliacoes` é preenchida com zero.
- **Variáveis consequência do alvo:** `preco`, `preco_no_piso`, `qtd_ofertas` e `tem_novos` ficam fora do modelo principal (entram só em um experimento de vazamento). `categoria_origem` e `pagina_origem` também não são usadas como preditoras.
- **Padronização textual e identificadores:** Títulos e autores em caixa alta tiveram a capitalização padronizada, corrigindo-se também casos de artigo posposto (como a conversão de `"Lançador de Cães, O"` para `"O Lançador de Cães"`). Os códigos ISBN-10 foram convertidos para o padrão ISBN-13.
- **Referência temporal:** `ano_final` é o menor valor disponível entre `ano_google` e `ano_estante`. A partir dele calcula-se `pos_2020` (1 se `ano_final` ≥ 2020).

## A.7 Considerações éticas

- **Contém dados pessoais?:** Não, no sentido de dados de pessoas físicas identificáveis sob a LGPD. A base contém nomes de autores de obras publicadas, que constituem dados de autoria em contexto público editorial (não dados pessoais de usuários da plataforma). Não foram coletados dados de compradores, vendedores ou avaliadores individuais em nenhuma das duas fontes.
- **Restrições de uso/redistribuição:**
  - **Estante Virtual:** Uso restrito a fins acadêmicos, sem redistribuição comercial, sem licença aberta de dados publicada pelo site.
  - **Google Books API:** Uso conforme os Termos de Serviço das APIs do Google, limitado a metadados bibliográficos fatuais, sem redistribuição em massa dos dados brutos da API fora do escopo desta disciplina.
- **`robots.txt` verificado?:** Sim. O `robots.txt` da Estante Virtual foi obtido via requisição HTTP e processado com `RobotFileParser` antes de qualquer coleta automatizada. Todas as URLs de teste (busca, página de produto e as três listagens usadas na coleta) retornaram `"Permitido: True"`. As regras de `Disallow` encontradas no arquivo referem-se exclusivamente a endpoints internos do sistema, não às páginas de busca e listagem efetivamente utilizadas. O arquivo bruto foi salvo em `data/raw/estantevirtual_robots.txt`, com registro de proveniência correspondente.