# Analisador de Avaliações de Clientes

Projeto prático do **Grupo 8** para a disciplina de **Processamento de Linguagem Natural** da **Universidade Federal do ABC (UFABC)**, no terceiro quadrimestre de 2026. Professor: Alexandre Donizeti Alves.

O projeto usa **LangChain** e **Gemini 3.5 Flash-Lite** para analisar avaliações em português de um e-commerce brasileiro. O objetivo é descobrir não só se os clientes estão satisfeitos, mas também o que motivou elogios e reclamações.

[**Abrir o notebook do projeto no GitHub**](./2026_Q3_PLN_PROJETO_PR%C3%81TICO_GRUPO_8.ipynb)

## O que o notebook faz

- **Análise de sentimentos:** classifica as avaliações como negativas, neutras ou positivas e compara o Gemini com o [XLM-RoBERTa multilíngue do CardiffNLP](https://huggingface.co/cardiffnlp/twitter-xlm-roberta-base-sentiment).
- **Classificação por tema:** atribui um tema principal a cada avaliação, como qualidade do produto, entrega e prazo ou atendimento.
- **Extração de palavras-chave:** identifica termos e expressões que resumem as avaliações positivas e negativas.
- **Perguntas e respostas com RAG:** indexa 1.000 avaliações com [embeddings multilíngues](https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2) e recupera as 8 mais relevantes para cada pergunta. O Gemini recebe esses textos como contexto para responder.

## Dados e metodologia

O córpus [B2W-Reviews01](https://huggingface.co/datasets/ruanchaves/b2w-reviews01) contém 132.373 avaliações. Após juntar título e comentário, normalizar espaços e filtrar textos ausentes ou fora da faixa de 40 a 600 caracteres, restaram 126.923 avaliações.

Para comparar os classificadores, foram sorteadas **150 avaliações, 30 por nota**. Os modelos recebem apenas o texto; as estrelas servem como referência para o sentimento: **1–2** = negativo, **3** = neutro e **4–5** = positivo. O notebook compara os resultados por acurácia, F1 macro e matrizes de confusão.

## Resultados

| Modelo | Acurácia | F1 macro |
| --- | ---: | ---: |
| Gemini 3.5 Flash-Lite | 76,7% | 0,693 |
| XLM-RoBERTa (CardiffNLP) | 74,7% | 0,652 |

O Gemini obteve o melhor desempenho na execução registrada, e **neutro** foi o sentimento mais difícil de identificar para os dois modelos. Na análise por tema, **55 das 60 avaliações negativas** da amostra se concentraram em qualidade do produto, entrega e prazo, divergência em relação ao anúncio e defeitos.

As notas nem sempre correspondem ao sentimento expresso no texto. Como a amostra tem o mesmo número de avaliações por nota, os resultados não representam a distribuição de opiniões do córpus completo. A classificação por tema também não captura todos os assuntos quando uma avaliação aborda mais de um.

## Equipe — Grupo 8

- Guilherme Arruda Panfiglio — RA: 11202230588
- Guilherme Leão de Oliveira — RA: 11202231193
- Mauricio Fagner Martins Rabelo — RA: 11202231013
