# Radar Copom: lendo o Banco Central com LangChain e Gemini

Projeto prático da disciplina de **Processamento de Linguagem Natural (2026-Q3)**, com o Prof. Alexandre Donizeti Alves.

## Sobre o projeto

A ideia do projeto foi usar um LLM para ler os **comunicados do Copom** (o comitê do Banco Central que decide a taxa Selic) e tirar informações úteis deles de forma automática. Os comunicados são pegos direto da API de Dados Abertos do Banco Central, e o processamento é feito com **LangChain** + **Gemini**.

Escolhi esse tema porque os comunicados são textos bem técnicos e parecidos entre si, então dá pra testar várias técnicas de PLN em cima deles e ainda conferir se o modelo acertou, comparando com os dados oficiais do próprio BCB.

## Tecnologias usadas

- **LLM:** Gemini 3.5 Flash-Lite (`gemini-3.5-flash-lite`)
- **Embeddings:** `gemini-embedding-001`
- **Framework:** LangChain (`langchain`, `langchain-google-genai`, `langchain-text-splitters`)
- **Outras bibliotecas:** pandas, requests, pydantic, spaCy (só o `displacy` para visualizar), matplotlib
- **APIs:**
  - Documentos do Copom (comunicados das reuniões)
  - SGS – Sistema Gerenciador de Séries Temporais do BCB (Selic, IPCA e dólar)

## O que o notebook faz

```
 API Copom (BCB) ──► Limpeza (regex) ──┬──► Sumarização
                                       ├──► Extração / NER ──► Validação com a API SGS (BCB)
                                       └──► Embeddings ──► RAG ──► Agentes (+ API SGS)
```

1. **Coleta e pré-processamento:** baixa os 8 últimos comunicados do Copom (mais ou menos 1 ano) e limpa o HTML com expressões regulares.
2. **Sumarização:** gera um resumo de cada comunicado em 3 tópicos (decisão, motivo e próximos passos), pensando em alguém que não é da área de economia.
3. **NER e extração de informação:** usando um esquema com `Pydantic`, o modelo extrai a decisão (subiu, manteve ou baixou), a taxa Selic, a variação em pontos-base, os riscos de alta da inflação e as entidades nomeadas (organização, local, indicador econômico e data/período). As entidades são destacadas no texto com o `displacy`.
4. **Validação:** a taxa Selic que o LLM extraiu é comparada com a série oficial **SGS 432 (Meta Selic)**, para ver se ele acertou. Também tem um gráfico comparando as duas.
5. **Perguntas e respostas (RAG):** os comunicados são divididos em trechos, viram embeddings e vão para uma base vetorial. Aí dá pra fazer perguntas e o modelo responde citando as reuniões. Como os comunicados repetem muitos parágrafos de uma reunião pra outra, eu removi os trechos repetidos para o retriever não trazer 5 cópias do mesmo parágrafo. Coloquei também uma pergunta fora do assunto (lucro do Itaú) para ver se o modelo diz que não encontrou.
6. **Agentes:** um agente com 3 ferramentas (consultar indicador no SGS, buscar nos comunicados e calcular o juro real pela equação de Fisher). No final tem um sistema multiagente simples, com um supervisor que manda as perguntas para um especialista em dados e um especialista em textos.

## Como rodar

O notebook foi feito para rodar no **Google Colab**.

1. Abrir o arquivo `2026-Q3_PLN_PROJETO_PRATICO.ipynb` no Colab.
2. Criar uma chave da API do Gemini em https://aistudio.google.com/apikey (a gratuita funciona).
3. Rodar as células em ordem. Na segunda célula ele vai pedir a chave (`GOOGLE_API_KEY`), é só colar.

As APIs do Banco Central são abertas, então não precisam de chave.

## Limitações

- As respostas do LLM mudam um pouco a cada execução, então os resumos e as extrações podem não sair iguais.
- As entidades nomeadas não são conferidas automaticamente, só a taxa Selic é validada com o SGS.
- Os agentes fazem várias chamadas ao modelo, então podem bater no limite da chave gratuita. Se der erro de limite, é só esperar um pouco e rodar de novo.

## Referências

- https://docs.langchain.com/oss/python/langchain/overview
- https://docs.langchain.com/oss/python/langchain/agents
- https://docs.langchain.com/oss/python/integrations/chat/google_generative_ai
- https://ai.google.dev/gemini-api/docs
- https://dadosabertos.bcb.gov.br/dataset/atas-comunicados-copom
- https://dadosabertos.bcb.gov.br/dataset/432-taxa-de-juros---meta-selic-definida-pelo-copom
- https://www.bcb.gov.br/controleinflacao/copom
