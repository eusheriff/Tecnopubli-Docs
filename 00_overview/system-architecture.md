# Arquitetura do Sistema - TecnoPubli

## Visão Geral

Sistema CRM/automação para prospecção de leads com integração WhatsApp e IA local.

## Componentes

```
┌─────────────────────────────────────────────────────────────────────┐
│                         TECNOPUBLI SYSTEM                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐              │
│  │  Frontend   │    │  Backend    │    │  Database   │              │
│  │  (Pages)    │←──→│  (Workers)  │←──→│    (D1)     │              │
│  └─────────────┘    └─────────────┘    └─────────────┘              │
│         ↑                  ↑                                        │
│         │                  │                                        │
│         │           ┌──────┴──────┐                                 │
│         │           │             │                                 │
│  ┌──────▼──────┐  ┌─▼───────┐  ┌──▼──────┐  ┌───────────┐          │
│  │  WhatsApp   │  │  Google │  │ Ollama  │  │   Email   │          │
│  │  Baileys    │  │  Places │  │  (IA)   │  │  Workers  │          │
│  └─────────────┘  └─────────┘  └─────────┘  └───────────┘          │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## Stack Tecnológico

| Camada | Tecnologia | Deploy |
|--------|------------|--------|
| Frontend | React + Vite | Cloudflare Pages |
| Backend | Cloudflare Workers | Edge |
| Database | D1 (SQLite) | Cloudflare |
| KV | Cloudflare KV | Sessions/Cache |
| IA | Ollama | Local + Tunnel |

## Fluxos Principais

1. **Prospecção de Leads**: Google Places → Análise → CRM
2. **WhatsApp Automation**: Baileys → Templates → Envio
3. **IA Local**: Ollama → Cloudflare Tunnel → Workers

## URLs de Produção

| Serviço | URL |
|---------|-----|
| Frontend | https://tecnopubli.pt |
| API | https://tecnopubli-api.xerifegomes.workers.dev |
| Health | /api/health |
| Monitoring | /api/monitoring/dashboard |
