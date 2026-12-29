# Chatbot de Primeiros Socorros — Imersão Alura + Google Gemini

Projeto desenvolvido na **Imersão Alura de 2025**, voltada ao uso prático do Google Gemini: criação de prompts eficazes, automação de tarefas e desenvolvimento com Google AI Studio e a API do Gemini.

A ideia: em uma emergência, o pânico embaralha o que a pessoa sabe. Um guia calmo, que orienta passo a passo a partir da situação descrita ("corte", "queimadura"), ajuda a agir com mais confiança até a ajuda especializada chegar. A IA não substitui atendimento médico — o projeto reforça isso nos prompts e nos avisos.

- 📄 Apresentação do projeto: https://sos-digital-v9dj6fk.gamma.site/
- 💬 Acesso ao chatbot: https://g.co/gemini/share/cf6a59ee8ef8
- ▶️ Notebook no Colab: [ChatBot_de_Primeiros_Socorros.ipynb](https://colab.research.google.com/github/G3orgeBS/imersao_alura/blob/main/ChatBot_de_Primeiros_Socorros.ipynb)

![Ressuscitação cardiopulmonar de emergência](https://github.com/user-attachments/assets/b9e69728-1b60-4d6a-9c05-1af3015cd136)

## O que tem aqui

| Arquivo | O que é |
| --- | --- |
| `ChatBot_de_Primeiros_Socorros.ipynb` | Notebook completo: instalação das bibliotecas, base de conhecimento e lógica de interação |

## Como funciona

1. **Base de conhecimento estruturada** — os protocolos básicos de primeiros socorros estão organizados em um dicionário Python, por situação, de forma lógica e reutilizável.
2. **RAG (Retrieval-Augmented Generation)** — o Gemini responde a partir dessa base, em vez de gerar respostas genéricas: a pergunta do usuário é convertida em embedding, os trechos relevantes são buscados por similaridade vetorial (FAISS) e só então o modelo formula a orientação.
3. **LangChain** orquestra a cadeia: processamento do texto, embeddings, busca vetorial e chamada ao LLM, mantendo o desenvolvimento modular.
4. **Segurança primeiro** — a recomendação de buscar ajuda profissional aparece de forma constante, nos prompts e nos avisos.

## Como reproduzir

1. Abra o notebook no Google Colab pelo botão acima (ou rode localmente com Jupyter).
2. Execute a primeira célula para instalar as bibliotecas (`google-generativeai`, `langchain`, `langchain-google-genai`, `faiss-cpu`, `langchain-community`).
3. Configure sua chave da API do Gemini como variável de ambiente/segredo do Colab — **nunca cole a chave direto no código**.
4. Rode as células seguintes: base de conhecimento e lógica de interação.

## Limitações e próximos passos

É uma prova de conceito. Para virar uma ferramenta confiável, precisaria de:

- Mais situações cobertas e protocolos sempre atualizados
- Fontes oficiais referenciadas (manuais de instituições de saúde, bombeiros, Cruz Vermelha)
- Diálogo iterativo, com perguntas de acompanhamento
- Reconhecimento de quando a situação foge da base — reforçando a busca por socorro profissional
- Validação do conteúdo por profissionais de saúde e socorristas
- Interface mais polida e acessível

## Tecnologias

- Python / Jupyter Notebook (Google Colab)
- Google Gemini (API)
- LangChain
- FAISS (busca vetorial)

## Autor

George Barros — economista e analista de dados.
📧 g3orgebs@gmail.com
