# Chatbot RAG no Telegram com n8n

Assistente no Telegram que responde perguntas em linguagem natural sobre uma base de documentos técnicos (PDF e Word) armazenada no Google Drive. As respostas são geradas apenas com base no conteúdo dos documentos, e o bot mantém memória da conversa para perguntas de seguimento.

Projeto construído com n8n, rodando localmente via Docker.

## Arquitetura

```
Fluxo 1 - Ingestão (manual)
Google Drive -> filtro (PDF/DOCX) -> download -> extração de texto
  -> divisão em chunks -> embeddings (Cohere) -> Qdrant

Fluxo 2 - Consulta
Telegram -> AI Agent (Gemini) <-> Memória (Simple Memory)
                              <-> Ferramenta: busca vetorial no Qdrant
          -> resposta no Telegram
```

## Stack

- **n8n**: orquestração dos fluxos
- **Docker / Docker Compose**: execução local do n8n e do Qdrant
- **mammoth** (npm): extração de texto de arquivos `.docx` em um nó Code
- **Qdrant**: banco de dados vetorial
- **Cohere**: embeddings multilíngues (`embed-multilingual-light-v3.0`)
- **Google Gemini**: modelo de linguagem que gera as respostas
- **Telegram Bot API**: interface com o usuário
- **ngrok**: túnel HTTPS público para o webhook do Telegram (ambiente local)

## Pré-requisitos

- Docker Desktop (no Windows, com WSL2)
- Conta no Google Cloud com a Drive API ativada e um OAuth Client configurado
- Chave de API da Cohere
- Chave de API do Google Gemini (Google AI Studio)
- Bot criado no Telegram via @BotFather
- Conta no ngrok

## Como rodar

1. Clone o repositório e entre na pasta.

2. Crie um arquivo `.env` com a URL pública do túnel:

   ```
   WEBHOOK_URL=https://SEU-SUBDOMINIO.ngrok-free.dev/
   ```

3. Suba os containers:

   ```
   docker compose up -d
   ```

4. Em outro terminal, abra o túnel:

   ```
   ngrok http 5678
   ```

   Se a URL do ngrok mudar, atualize o `.env` e rode `docker compose up -d` novamente.

5. Acesse o n8n em `http://localhost:5678`, crie o usuário local e importe os fluxos da pasta `workflows/` (menu do fluxo > Import from file).

6. Cadastre as credenciais no n8n: Google Drive (OAuth2), Cohere, Qdrant (`http://qdrant:6333`), Google Gemini e Telegram.

7. Nos fluxos importados, ajuste a pasta do Drive e os demais valores específicos do seu ambiente.

8. Execute o fluxo de ingestão manualmente para indexar os documentos e publique o fluxo de consulta.

## Por que uma imagem customizada do n8n

O nó Code precisa da biblioteca `mammoth`, que não vem na imagem oficial. O `Dockerfile` instala o pacote e o `docker-compose.yml` libera o uso com `NODE_FUNCTION_ALLOW_EXTERNAL=mammoth`.

## Limitações conhecidas

- A busca é semântica: perguntas de contagem ("quantos documentos existem?") não são respondidas, pois a ferramenta retorna trechos relevantes, não agregações.
- O plano gratuito da Cohere (trial) limita as chamadas de API por mês, o que pode ser insuficiente para reindexações grandes e uso contínuo.
- A URL do ngrok no plano gratuito pode mudar a cada reinício, exigindo atualização do webhook e nova publicação do fluxo.
- A ingestão é manual; novos documentos exigem rodar o fluxo novamente.

## Segurança

- Nenhuma credencial é versionada neste repositório. Use `.env` e o cofre de credenciais do n8n.
- Os documentos e os dados indexados não fazem parte do repositório.
- Controle de acesso por ID de usuário do Telegram (lista de aprovados com fluxo de solicitação) está planejado como próximo passo.

## Próximos passos

- Controle de acesso por ID do Telegram
- Ingestão automática agendada
- Ferramenta adicional para perguntas de contagem e catálogo
- Metadados com o nome do arquivo de origem em cada trecho, para citar fontes nas respostas
