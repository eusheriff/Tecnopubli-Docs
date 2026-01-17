# CRM Integration - TecnoPubli

> Consolidado de: `CRM-INTEGRATION-COMPLETE.md`, `README-CRM.md`

## Visão Geral

Sistema CRM inteligente integrado ao dashboard, com análise de leads via Google Places API e automação via WhatsApp.

## Funcionalidades

### Busca Inteligente de Leads
- Integração Google Places API
- Análise de qualidade de website (sem site / básico / profissional)
- Filtro geográfico hierárquico (Estado → Cidade)
- Raio de busca configurável (1km - 10km)

### Campanhas Automatizadas
- Segmentação por qualidade de website
- Controle de intervalo entre mensagens (15s - 120s)
- Limite configurável de leads por campanha
- Rastreamento em tempo real

### Templates por Tipo de Lead
| Tipo | Abordagem |
|------|-----------|
| Sem Site | Oferta completa de criação |
| Site Básico | Upgrade para profissional |
| Site Profissional | Otimização e manutenção |

## Arquivos Principais

| Arquivo | Descrição |
|---------|-----------|
| `src/components/dashboard/CRMPanel.tsx` | Componente principal |
| `src/worker/services/simple-crm.ts` | Serviço backend |
| `migrations/crm-schema.sql` | Schema D1 |

## API Endpoints

```
POST /api/crm/search              # Buscar leads
POST /api/crm/campaign/start      # Iniciar campanha
GET  /api/crm/campaigns           # Listar campanhas
GET  /api/crm/campaign/:id/status # Status campanha
GET  /api/crm/templates           # Templates disponíveis
POST /api/crm/whatsapp/init       # Inicializar WhatsApp
GET  /api/crm/whatsapp/status     # Status WhatsApp
```

## Database Schema (D1)

```sql
crm_leads       -- Leads coletados com análise de website
crm_campaigns   -- Campanhas ativas/concluídas
crm_messages    -- Mensagens enviadas
crm_responses   -- Respostas dos leads
```

## Fluxo de Trabalho

1. Acessar aba "🎯 CRM Inteligente"
2. Selecionar Estado/Cidade
3. Escolher tipo de negócio e raio
4. Clicar "Buscar e Analisar"
5. Filtrar por qualidade de website
6. Configurar e iniciar campanha
7. Acompanhar na aba "Campanhas"

---

*Documentação original: 19 Jan 2025*
