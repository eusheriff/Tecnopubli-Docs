# Rotação de Chaves - TecnoPubli

> [!CAUTION]
> As seguintes chaves foram encontradas expostas em arquivos commitados e DEVEM ser rotacionadas imediatamente.

## Chaves Comprometidas

| Serviço | Tipo | Ação |
|---------|------|------|
| WhatsApp Business | API Token | Regenerar no Meta Business Suite |
| Google Places | API Key | Revogar e criar nova no Cloud Console |
| Gemini AI | API Key | Revogar e criar nova no AI Studio |
| Google Sheets | API Key | Revogar e criar nova no Cloud Console |

## Passos para Rotação

### 1. WhatsApp Business API
1. Acesse: https://business.facebook.com/settings/system-users
2. Selecione o System User
3. Clique em "Generate New Token"
4. Configure via: `wrangler secret put WHATSAPP_API_TOKEN`

### 2. Google APIs (Places, Gemini, Sheets)
1. Acesse: https://console.cloud.google.com/apis/credentials
2. Selecione cada API Key comprometida
3. Clique em "Regenerate Key" ou delete e crie nova
4. Configure via: `wrangler secret put <NOME_DA_KEY>`

### 3. Aplicar Secrets no Cloudflare

```bash
# No diretório do projeto
wrangler secret put JWT_SECRET
wrangler secret put WHATSAPP_API_TOKEN
wrangler secret put WHATSAPP_PHONE_NUMBER_ID
wrangler secret put WHATSAPP_VERIFY_TOKEN
wrangler secret put GOOGLE_PLACES_API_KEY
wrangler secret put GEMINI_API_KEY
wrangler secret put GOOGLE_SHEETS_API_KEY
wrangler secret put GOOGLE_SHEETS_SPREADSHEET_ID
```

### 4. Verificar Deploy
```bash
wrangler deploy
curl https://tecnopubli-api.xerifegomes.workers.dev/api/health
```

## Prevenção Futura

- ✅ Nunca commitar `.env` (já no .gitignore)
- ✅ Usar `wrangler secret` para valores sensíveis
- ✅ CI verifica padrões de chaves expostas
- ✅ `.env.example` documenta variáveis sem valores
