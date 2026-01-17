# ADR-001: Segurança de Secrets

**Status**: Aceito  
**Data**: 2026-01-17  
**Contexto**: Auditoria identificou chaves de API expostas em arquivos versionados

## Decisão

1. **Secrets nunca em código**: Usar Cloudflare Secrets para valores sensíveis
2. **wrangler.toml limpo**: Apenas configuração estrutural, sem valores de API
3. **.env.example obrigatório**: Documentar variáveis sem valores reais
4. **CI verifica exposição**: Job de security-check em cada PR

## Consequências

- ✅ Chaves rotacionadas não ficam expostas no histórico
- ✅ Novos desenvolvedores sabem quais variáveis configurar
- ⚠️ Deploy requer `wrangler secret put` antes do primeiro uso

## Comandos de Referência

```bash
# Configurar secret
wrangler secret put JWT_SECRET

# Listar secrets
wrangler secret list

# Deletar secret
wrangler secret delete JWT_SECRET
```
