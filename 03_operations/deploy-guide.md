# Guia de Deploy - TecnoPubli

> Consolidado de: `DEPLOY-SUMMARY-2025-09-24.md`, `GUIA-MIGRACAO-GOOGLE-CLOUD.md`, `gcloud-deploy-setup.md`

## Arquitetura Atual

| Componente | Plataforma | URL |
|------------|------------|-----|
| Frontend | Cloudflare Pages | https://tecnopubli.pt |
| Backend | Cloudflare Workers | https://tecnopubli-api.xerifegomes.workers.dev |
| Database | Cloudflare D1 | tecnopubli-db-prod |
| IA Local | Ollama + Tunnel | [URL dinâmica] |

## Deploy Frontend (Cloudflare Pages)

```bash
npm run build
wrangler pages publish dist
```

**Verificação:**
```bash
curl -s https://tecnopubli.pt | grep -i "tecnopubli"
```

## Deploy Backend (Cloudflare Workers)

```bash
wrangler publish
```

**Verificação:**
```bash
curl https://tecnopubli-api.xerifegomes.workers.dev/api/health
# {"status":"ok","timestamp":"..."}
```

## Desenvolvimento Local

```bash
# Frontend
npm run dev

# Backend
wrangler dev

# IA Local
ollama serve
./setup-ollama-tunnel-production.sh
```

## URLs de Monitoramento

| Endpoint | Descrição |
|----------|-----------|
| `/api/health` | Health check |
| `/api/monitoring/dashboard` | Dashboard API |
| `/api/monitoring/stats` | Estatísticas |

## Google Cloud (PAUSADO)

> Status: 161 erros TypeScript - deixado para correção futura

Scripts disponíveis mas não em uso:
- `deploy-gcloud.sh`
- `deploy-gcloud-fixed.sh`
- `setup-google-cloud-migration.sh`

## Checklist de Deploy

- [ ] Build passa sem erros
- [ ] Variáveis de ambiente configuradas
- [ ] D1 Database migrado
- [ ] KV Namespaces criados
- [ ] Health check respondendo
- [ ] IA Tunnel ativo (se necessário)

---

*Documentação original: 24 Set 2025*
