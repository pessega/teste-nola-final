# Agente de IA - Atendimento ao cliente - Nola

Este repositório contém o fluxo desenvolvido para o teste técnico Nola.

## 🖥️ Pré-requisitos

Antes de executar o fluxo, você precisa ter:

- n8n instalado localmente
- Conta e API Key do **OpenRouter** para o nó AI Agent
- **Evolution API** configurada
- Docker e Docker Compose, caso queira rodar n8n em container

---

## 🚀 Como rodar localmente

1. Instale o Docker e Docker Compose.
2. Clone este repositório ou extraia o `.zip`.
3. Suba o ambiente:

   ```bash
   docker compose up -d
   ```

4. Abra o navegador em: [http://localhost:5678](http://localhost:5678)
5. Importe o fluxo:

   - Clique no menu no canto superior direito → "Import from File"
   - Selecione `nola-test.json`

---

## 🔑 Configurar credenciais

Este fluxo utiliza integrações que dependem de chaves de API. Configure diretamente no painel de credenciais do n8n:

| Serviço       | Descrição                                                                          |
| ------------- | ---------------------------------------------------------------------------------- |
| OpenRouter    | Criar credencial no n8n e inserir sua API Key                                      |
| Evolution API | Criar credencial para envio de mensagens via WhatsApp ou outro canal, se utilizado |

---

## 💡 Observações

- Este fluxo foi desenvolvido **para execução local**, conforme solicitado.
- O tom e personalidade do agente de IA, foi declarado em **System Message** no nó AI Agent.
