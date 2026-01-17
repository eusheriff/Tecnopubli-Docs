# Email Routing - TecnoPubli

> Consolidado de: `CONFIGURACAO_GMAIL_CONCLUIDA.md`, `SOLUCAO_QUOTA_IMAP.md`

## Arquitetura

Cloudflare Email Workers para roteamento de emails do domínio tecnopubli.pt.

## Workers Disponíveis

| Worker | Localização | Função |
|--------|-------------|--------|
| tecnopubli-allowlist | `email-workers/tecnopubli-allowlist/` | Filtragem por allowlist |
| tecnopubli-combined | `email-workers/tecnopubli-combined/` | Roteamento combinado |

## Configuração

Cada worker tem seu próprio `wrangler.toml`:

```toml
# email-workers/tecnopubli-allowlist/wrangler.toml
name = "tecnopubli-email-allowlist"
main = "src/index.ts"
```

## Scripts de Configuração

| Script | Função |
|--------|--------|
| `scripts/setup-email-routing.js` | Configuração principal |
| `scripts/configure-email-routes.js` | Rotas específicas |
| `scripts/fix-email-routing.js` | Correções |
| `scripts/test-email-workers.js` | Testes |

## Problemas Resolvidos

- **Quota IMAP**: Limitações do Gmail resolvidas
- **Roteamento**: Cloudflare Email Workers

---

*Documentação original: 2025*
