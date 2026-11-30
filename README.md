# Radar Legislativo

Projeto prático de **Processamento de Linguagem Natural [2026-Q3]**, UFABC, Prof. Alexandre Donizeti Alves.

A partir do nome de um deputado e de um período, o notebook gera um **Boletim do Cidadão**: o que o parlamentar fala, o que propõe e como vota.

**Notebook:** [Trabalho_PLN_final.ipynb](Trabalho_PLN_final.ipynb)

## Tecnologias

- **LangChain** (LCEL, saída estruturada com Pydantic, `RunnableParallel`, RAG e agente)
- **Google Gemini**: `gemini-3.5-flash-lite` e `gemini-embedding-001`
- **API de Dados Abertos da Câmara dos Deputados**: https://dadosabertos.camara.leg.br
- **Chroma** (banco vetorial) e **spaCy** (comparação de entidades nomeadas)

## O que o notebook faz

1. Corrige as transcrições dos discursos e identifica tema, emoção, postura sobre o governo, entidades e palavras-chave.
2. Traduz as ementas dos projetos para linguagem simples e procura projetos parecidos.
3. Compara a posição defendida em discurso com o voto nominal, mostrando o trecho que a comprova.
4. Junta os três ramos em um boletim.
5. Responde perguntas com RAG e um agente com ferramentas.

## Como executar

1. Abra o notebook no Google Colab.
2. Crie o segredo `GOOGLE_API_KEY` (ícone de chave na barra lateral) e libere o acesso ao notebook.
3. Use *Ambiente de execução → Executar tudo*. No plano gratuito, a execução leva alguns minutos por causa do limite de chamadas.

Para auditar outro deputado, preencha o formulário **Escolha o deputado e o período** (nome, data de início e data de fim) e execute tudo de novo. Os campos já vêm preenchidos com um exemplo, e o notebook mostra três sugestões de deputados. Se o nome ou o período tiver algum problema, ele para e explica o que ajustar.

## Limitações

A análise usa uma amostra do período e interpretações automáticas de um modelo de linguagem, que podem errar. Uma "possível contradição" é um convite a conferir o trecho e a fonte, não uma conclusão.

## Autores

- Lucas Jácome Cabral
- Gabriela Tamura Makibara
- Caique Castro Rodrigues
- Gabriel dos Santos Gomes
