# Ollama / IA Local - TecnoPubli

> Consolidado de: `OLLAMA-CLOUDFLARE-TUNNEL-COMPLETO.md`, `OLLAMA_LOCAL_IMPLEMENTACAO.md`, `OLLAMA_PRONTO_PARA_USO.md`

## Objetivo

Conectar Ollama local aos Cloudflare Workers via túnel, permitindo IA local sem custos.

## Economia

| Método | Custo/análise | Mensal |
|--------|---------------|--------|
| Gemini API | ~$40 | $200+ |
| Ollama Local | $0 | **$0** |

## Configuração

### wrangler.toml
```toml
# Produção
OLLAMA_BASE_URL = "https://[tunnel].trycloudflare.com"
OLLAMA_MODEL = "llama3:latest"
OLLAMA_TIMEOUT = "30000"
AI_SERVICE_TYPE = "ollama"

# Desenvolvimento
OLLAMA_BASE_URL = "http://localhost:11434"
```

## Sistema de Fallback

O `OllamoLocalService` tenta automaticamente:
1. Túnel Cloudflare (produção)
2. `http://localhost:11434` (desenvolvimento)
3. `http://127.0.0.1:11434` (backup)

## Scripts

| Script | Uso |
|--------|-----|
| `setup-ollama-tunnel-production.sh` | Cria túnel + atualiza config |
| `start-ollama-tunnel.sh` | Túnel temporário simples |
| `test-ollama-integration.ts` | Worker de teste |

## Modelos Disponíveis

```bash
llama3:latest (8B)        # ✅ Principal
qwen2.5-coder:7b          # Para código
deepseek-coder:6.7b       # Para programação
nomic-embed-text:latest   # Para embeddings
```

## Como Usar

### Desenvolvimento
```bash
ollama serve
wrangler dev
# Usa localhost:11434 automaticamente
```

### Produção
```bash
ollama serve
./setup-ollama-tunnel-production.sh
wrangler deploy
```

## Troubleshooting

```bash
# Túnel não funciona?
kill $(cat tunnel-info.txt | grep PID | cut -d: -f2)
./setup-ollama-tunnel-production.sh

# Modelo não encontrado?
ollama pull llama3:latest
ollama list
```

---

*Documentação original: 24 Set 2025*
