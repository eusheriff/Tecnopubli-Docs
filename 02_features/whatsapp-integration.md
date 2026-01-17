# WhatsApp Integration - TecnoPubli

> Consolidado de: `BAILEYS-WHATSAPP-README.md`, `WHATSAPP_WEB_SISTEMA_COMPLETO.md`

## Arquitetura

```
┌─────────────────────────────────────────────────────────────────┐
│                    WHATSAPP INTEGRATION                         │
├─────────────────────────────────────────────────────────────────┤
│  React Dashboard  ←→  API Endpoints  ←→  Baileys/Puppeteer     │
│  (Interface)          (Controllers)      (WhatsApp Web)         │
└─────────────────────────────────────────────────────────────────┘
```

## Componentes Principais

### Backend Services
| Arquivo | Descrição |
|---------|-----------|
| `src/services/baileys-whatsapp.ts` | Serviço principal Baileys |
| `src/services/baileys-crm-integration.ts` | Integração com CRM |
| `src/worker/baileys-handler.ts` | Handler para Worker API |
| `src/worker/services/whatsapp-web.ts` | Serviço WhatsApp Web |
| `src/worker/services/whatsapp-web-templates.ts` | 7 templates de mensagens |

### Frontend
| Arquivo | Descrição |
|---------|-----------|
| `src/components/baileys/BailleysDashboard.tsx` | Dashboard Baileys |
| `src/components/dashboard/WhatsAppWebDashboard.tsx` | Dashboard WhatsApp Web |

## API Endpoints

### Baileys
```
POST /api/baileys/start          # Iniciar sistema
POST /api/baileys/stop           # Parar sistema
GET  /api/baileys/status         # Status completo
GET  /api/baileys/qr             # Obter QR Code
POST /api/baileys/send-message   # Enviar mensagem
```

### WhatsApp Web
```
GET  /api/whatsapp-web/status       # Status da sessão
POST /api/whatsapp-web/initialize   # Inicializar
POST /api/whatsapp-web/send-bulk    # Enviar em lote
GET  /api/whatsapp-web/queue        # Visualizar fila
```

## Templates Disponíveis

| ID | Trigger | Uso |
|----|---------|-----|
| `web_intro_1` | Apresentação | Primeiro contato |
| `web_followup_1/2` | Follow-up | Acompanhamento |
| `web_proposal_1` | Proposta | Oferta comercial |
| `web_urgent_1` | Urgente | Ação imediata |
| `web_reactivation_1` | Reativação | Lead inativo |
| `web_final_1` | Final | Última tentativa |

## Como Usar

```bash
# 1. Iniciar Worker
wrangler dev --port 8788

# 2. Testar sistema
./test-baileys-system.sh

# 3. Conectar WhatsApp
POST /api/baileys/start
GET  /api/baileys/qr     # Escanear QR Code
```

## Sistema Anti-Spam

- **Delays**: 3-7s entre mensagens normais, 10-15s após falhas
- **Retry**: 3 tentativas com reagendamento
- **Rate Limiting**: Controle de velocidade
- **Queue**: Fila persistente com status

## Economia

| Método | Custo/msg | 1.000 msgs/mês |
|--------|-----------|----------------|
| WhatsApp Business API | R$ 0,05 | R$ 50,00 |
| WhatsApp Web Automação | R$ 0,00 | **R$ 0,00** |

---

*Documentação original: 24 Set 2025*
