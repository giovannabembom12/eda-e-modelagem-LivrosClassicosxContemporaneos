# Log de proveniência

Universidade Federal do Amazonas (UFAM) - Instituto de Computação
Ciência de Dados (2026/2) - Trabalho final: Storytelling com dados

Grupo: Benjamim Isaac Ribeiro Lima, Giovanna Bembom da Silva Bandeira, Manfred Lima Veiga e Maria Flach da Costa.

## Onde está o log

O log completo está em `data/raw/_proveniencia.tsv`: um arquivo de texto separado por tabulação (UTF-8), com **2.084 registros**, um para cada requisição feita durante a coleta.

| Coluna | O que registra |
|---|---|
| `coletado_em` | Data e hora da requisição (ISO 8601) |
| `arquivo` | Nome do arquivo bruto salvo, ou `(nao salvo)` / `(falha na requisicao)` |
| `url` | Endereço acessado |
| `metodo` | Método HTTP (todas as requisições são `GET`) |
| `parametros` | Parâmetros da consulta, em JSON (usados nas chamadas à API do Google Books) |
| `descricao` | Para que serviu a requisição |

Os registros vão de 18/09/2026 21:17 a 18/09/2026 22:09, a execução final da coleta descrita no `dataset_card.md`.

## O que foi coletado

| Fonte | Requisição | Registros | Onde está o arquivo bruto |
|---|---|---|---|
| Estante Virtual | `robots.txt`, verificado antes da coleta | 1 | `data/raw/estantevirtual_robots.txt` |
| Estante Virtual | Páginas de listagem: `mais_vendidos` (5), `literatura_brasileira` (10) e `literatura_estrangeira` (10) | 25 | `docs/proveniencia/estantevirtual_<categoria>_pagina_NNN.html` |
| Estante Virtual | Página individual de cada livro, para extrair o ISBN | 1.143 acessos, 1.000 páginas diferentes (o mesmo livro aparece em mais de uma listagem) | `docs/proveniencia/estantevirtual_produto_*.html` |
| Estante Virtual | Página individual que falhou por tempo esgotado (`ConnectTimeout`) | 1 | não salvo |
| Google Books API | Busca por título e autor (`intitle:` + `inauthor:`, até 40 resultados) | 914: 668 com resultado e 246 sem resultado ou com erro | `data/raw/google_books_<titulo>.json` (668 arquivos) |
| **Total** | | **2.084** | |

Os anúncios extraídos das listagens estão consolidados em `data/raw/estantevirtual_bruto_consolidado.csv` (1.009 anúncios). Esse arquivo e os JSONs do Google Books são a entrada do `notebooks/01_eda.ipynb`.

## Ampliação da base

A ampliação **não fez coleta nova**: nenhuma página foi raspada de novo e nenhuma consulta nova foi feita à API. Por isso o log não ganhou registros novos.

A base passou de 489 para 596 livros (595 após o tratamento) porque o cruzamento entre as duas fontes foi corrigido. A chave de junção em camadas recuperou livros cujos arquivos já estavam em `data/raw/`, mas que o pipeline original descartava. O diagnóstico e a correção estão na seção "Ampliação da base" do `01_eda.ipynb` e na seção A.2 do `dataset_card.md`.

## Cuidados na coleta

- O `robots.txt` foi verificado antes de qualquer requisição, e as páginas usadas estavam permitidas.
- Houve pausa de 1 segundo entre requisições e um limite de 10 páginas por categoria.
- O agente coletor foi identificado no `User-Agent`.
- O uso dos dados é estritamente acadêmico, sem redistribuição comercial.

Detalhes sobre fontes, licenças e termos de uso estão na seção A.3 do `dataset_card.md`.
