# 🍕 WhatsApp Order Bot — n8n + WAHA

Bot de atendimento automático para WhatsApp construído sem código, usando n8n como orquestrador de fluxo, WAHA API para conexão com WhatsApp e OpenAI para respostas inteligentes.

---

## 🤖 O que o bot faz

- Recebe mensagens via webhook do WAHA
- Filtra grupos, broadcasts e mensagens do próprio número
- Roteia mensagens por intenção (saudação, menu, atendente, fallback)
- Usa IA (OpenAI) para responder perguntas sobre o estabelecimento
- Envia respostas formatadas de volta via WAHA API
- Focado em pedidos diretos — sem agendamento

---

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| n8n | Orquestração do fluxo (no-code) |
| WAHA API | Conexão com WhatsApp |
| OpenAI API | Respostas inteligentes via IA |
| Docker | Hospedagem local do WAHA e n8n |

---

## ⚙️ Como rodar

### Pré-requisitos

- Docker instalado
- n8n rodando (local ou cloud)
- WAHA rodando via Docker
- Conta na OpenAI com API Key

### Subindo o WAHA com Docker

```bash
docker run -d \
  -p 3000:3000 \
  --name waha \
  devlikeapro/waha
```

### Configurando o n8n

1. Importe o arquivo `workflow.json` no n8n
2. Configure as credenciais da OpenAI no n8n
3. Ative o workflow

### Configurando o WAHA

1. Acesse `http://localhost:3000`
2. Crie uma sessão com o nome `default`
3. Configure o webhook apontando para a URL do n8n:
   ```
   http://SEU_IP:5678/webhook/whatsapp
   ```
4. Escaneie o QR Code com o WhatsApp

---

## 📁 Estrutura

```
whatsapp-order-bot-n8n/
├── workflow.json     # Fluxo exportado do n8n
└── README.md
```

---

## 🔄 Fluxo do bot

```
Webhook → Filtro (IF) → Set dados → Switch
                                     ├── Saudação
                                     ├── Menu
                                     ├── Atendente → OpenAI → Resposta
                                     └── Fallback
```

---

## ⚠️ Observações

- Usa WAHA Core (gratuito) — suporta apenas 1 sessão com nome `default`
- Se WAHA e n8n rodarem em containers separados, use o IP da máquina host no webhook (não `localhost`)
- Este bot é focado em **pedidos imediatos** — sem agendamento
- Uma evolução com agendamento e banco de dados está em desenvolvimento

---

## 👤 Autor

**Sergio Santos** — [@sergio088](https://github.com/sergio088)
