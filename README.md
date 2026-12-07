# 🚗 iAutos Bot — Assistente virtual com RAG

Chatbot de atendimento para a **iAutos**, um marketplace (fictício) de classificados de veículos. Ele responde dúvidas de compradores e vendedores sobre regras e políticas da plataforma usando **IA generativa com RAG (Retrieval-Augmented Generation)**: as respostas são baseadas exclusivamente no documento oficial da empresa, e não no "conhecimento geral" do modelo.

Projeto desenvolvido para o módulo **Gen AI Databases** do **MBA em Engenharia de Dados da FIAP**.

## O problema

Atendimento ao cliente costuma receber as mesmas perguntas repetidas vezes ("como funciona o modelo de negócios?", "quais são as políticas para compradores?"). As respostas já existem em documentos internos, mas encontrá-las leva tempo. O iAutos Bot lê esse material e responde em linguagem natural, com segurança:

- responde **somente com base no documento** fornecido;
- quando a informação não está no material, responde o que for possível e **encaminha para o suporte humano**;
- quando a pergunta foge do tema, **não inventa** — direciona para o suporte.

## Arquitetura

```mermaid
flowchart LR
    A[PDF de políticas] --> B[PyPDFLoader]
    B --> C[Semantic Chunking<br/>SemanticChunker]
    C --> D[Embeddings<br/>Azure OpenAI<br/>text-embedding-3-small]
    D --> E[(Chroma<br/>base vetorial)]
    U[Pergunta do usuário<br/>Streamlit] --> F[Retriever<br/>top 3 trechos]
    E --> F
    F --> G[Prompt com persona,<br/>regras e histórico]
    U --> G
    G --> H[LLM<br/>Azure OpenAI]
    H --> I[Resposta no chat]
```

1. **Ingestão:** o PDF é carregado com `PyPDFLoader`.
2. **Fatiamento semântico:** em vez de cortar o texto em blocos de tamanho fixo, o `SemanticChunker` divide o conteúdo onde o assunto muda (limiar por percentil), o que gera trechos mais coerentes para a busca.
3. **Vetorização:** os trechos viram embeddings (Azure OpenAI) e são indexados no **Chroma**.
4. **Recuperação:** a cada pergunta, os 3 trechos mais relevantes são recuperados.
5. **Geração:** um prompt com persona e diretrizes de comportamento, o histórico da conversa e o contexto recuperado vão para o LLM, montados como uma cadeia **LCEL** do LangChain.
6. **Interface:** chat em **Streamlit** com histórico, perguntas sugeridas e botão para limpar a conversa.

## Tecnologias

| Camada | Ferramentas |
| --- | --- |
| Orquestração | LangChain (LCEL), langchain-experimental |
| Modelos | Azure OpenAI (chat e embeddings) |
| Base vetorial | Chroma |
| Documentos | PyPDF |
| Interface | Streamlit |
| Ambiente | Dev Container |

## Estrutura do projeto

```
├── app.py                 # Interface de chat (Streamlit)
├── src/
│   ├── rag_pipeline.py    # Ingestão, fatiamento semântico, Chroma e cadeia RAG
│   └── config.py          # Configurações e credenciais (via st.secrets)
├── data/                  # Documento de políticas da iAutos (PDF)
├── .streamlit/            # Tema da interface
├── .devcontainer/         # Ambiente de desenvolvimento
├── .env.example.txt       # Exemplo das variáveis necessárias
└── requirements.txt
```

## Como executar

1. Clone o repositório e instale as dependências:

   ```bash
   git clone https://github.com/neorh/Gen_AI_Databases.git
   cd Gen_AI_Databases
   pip install -r requirements.txt
   ```

2. Crie o arquivo `.streamlit/secrets.toml` com as credenciais do seu recurso Azure OpenAI (veja `.env.example.txt`):

   ```toml
   AZURE_OPENAI_ENDPOINT = "https://seu-recurso.openai.azure.com/"
   AZURE_OPENAI_API_KEY = "sua_chave_aqui"
   AZURE_DEPLOYMENT_NAME = "nome_do_deployment_do_chat"
   # opcional: AZURE_OPENAI_API_VERSION = "2024-02-01"
   ```

   O deployment de embeddings esperado se chama `text-embedding-3-small` (ajustável em `src/config.py`).

3. Rode o app:

   ```bash
   streamlit run app.py
   ```

> As credenciais ficam fora do código e não devem ser versionadas.

## Próximos passos

- Persistir a base vetorial para não reprocessar o PDF a cada inicialização.
- Exibir as fontes (trechos do documento) usadas em cada resposta.
- Criar um conjunto de perguntas de teste para avaliar a qualidade das respostas.

## Autor

**Raphael Caldeira** — [LinkedIn](https://www.linkedin.com/in/raphael-caldeira-4a7640224)
