# Monitoramento - TecnoPubli

> Consolidado de: `SISTEMA_MONITORAMENTO_COMPLETO.md`

## Arquitetura

```
┌─────────────────────────────────────────────────────────────────┐
│                    API MONITORING SYSTEM                        │
├─────────────────────────────────────────────────────────────────┤
│  Dashboard  ←→  Quota Manager  ←→  Circuit Breakers  ←→  Alerts │
└─────────────────────────────────────────────────────────────────┘
```

## Componentes

| Arquivo | Função |
|---------|--------|
| `api-quota-manager.ts` | Controle de quotas e rate limiting |
| `api-circuit-breakers.ts` | Fallbacks quando APIs falham |
| `api-dashboard.ts` | Interface web de monitoramento |
| `api-alerts.ts` | Sistema multi-canal de alertas |
| `api-monitoring-system.ts` | Orquestrador central |

## APIs Monitoradas

| API | Limite/dia | Rate Limit | Fallback |
|-----|------------|------------|----------|
| Google Places | 100.000 | 100/s | Base brasileira local |
| Google Sheets | 300.000 | 100/s | Cache KV |
| Gemini AI | 1.500 | 1/s | Respostas por regras |
| WhatsApp | 1.000 | 10/s | Queue para retry |

## Endpoints

```
GET  /api/monitoring/dashboard           # Interface web
GET  /api/monitoring/stats               # Estatísticas JSON
GET  /api/monitoring/health              # Health check
POST /api/monitoring/reset-circuit-breaker
POST /api/monitoring/test-alert
GET  /api/monitoring/logs
```

## Circuit Breaker States

| Estado | Significado |
|--------|-------------|
| 🟢 CLOSED | API funcionando |
| 🟡 HALF_OPEN | Testando recuperação |
| 🔴 OPEN | Bloqueada, usando fallback |

## Thresholds de Alerta

| Nível | % Quota | Ação |
|-------|---------|------|
| ⚠️ Warning | 80% | Alerta preventivo |
| 🔶 Critical | 90% | Alerta crítico |
| 🚨 Emergency | 95% | Bloqueio iminente |

## Variáveis de Ambiente

```bash
ADMIN_WHATSAPP_NUMBERS="+5522999999999"
ADMIN_EMAILS="admin@tecnopubli.pt"
EMAIL_API_KEY="[key]"
```

---

*Documentação original: 24 Set 2025*
