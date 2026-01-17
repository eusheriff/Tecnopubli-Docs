# 🎯 CRM Simplificado Tecnopubli

Sistema focado para **busca automática de leads** e **envio gratuito via WhatsApp Web**.

---

## 📋 O que este CRM faz?

1. **Busca empresas** via Google Places API
2. **Analisa qualidade do site** (sem site, site básico, site profissional)
3. **Envia mensagens automaticamente** via WhatsApp Web (100% GRATUITO usando Baileys)
4. **Rastreia respostas** e gerencia follow-ups

---

## 🚀 Quick Start

### 1. Conectar WhatsApp Web

Antes de enviar mensagens, você precisa conectar seu número do WhatsApp:

```bash
# Via API
curl -X POST https://tecnopubli-api.xerifegomes.workers.dev/api/crm/whatsapp/init

# Resposta incluirá um QR Code
{
  "success": true,
  "data": {
    "qrCode": "data:image/png;base64,...",
    "status": "connecting"
  }
}
```

**No Dashboard:**
1. Acesse `/admin` → Aba "CRM"
2. Clique em "Conectar WhatsApp Web"
3. Escaneie o QR Code com seu celular
4. Aguarde status "Conectado ✅"

### 2. Buscar Leads

```bash
# Buscar restaurantes sem site no Rio de Janeiro
curl -X POST https://tecnopubli-api.xerifegomes.workers.dev/api/crm/search \
  -H "Content-Type: application/json" \
  -d '{
    "city": "Rio de Janeiro",
    "state": "RJ",
    "businessType": "restaurante",
    "maxResults": 50
  }'
```

**Resposta:**
```json
{
  "success": true,
  "data": {
    "leads": [
      {
        "id": "uuid-here",
        "name": "Restaurante do João",
        "phone": "+5521999999999",
        "address": "Rua X, Centro",
        "category": "restaurante",
        "city": "Rio de Janeiro",
        "state": "RJ",
        "website": "Sem site",
        "websiteAnalysis": {
          "hasWebsite": false,
          "quality": "none",
          "priority": "high",
          "recommendedAction": "Oferecer criação de site profissional"
        },
        "rating": 4.5,
        "status": "novo"
      }
    ],
    "summary": {
      "total": 50,
      "noWebsite": 32,
      "basicWebsite": 15,
      "professionalWebsite": 3
    }
  }
}
```

### 3. Iniciar Campanha Automatizada

```bash
curl -X POST https://tecnopubli-api.xerifegomes.workers.dev/api/crm/campaign \
  -H "Content-Type: application/json" \
  -d '{
    "city": "Rio de Janeiro",
    "state": "RJ",
    "businessType": "restaurante",
    "maxLeads": 30,
    "targetQuality": "none",
    "autoSend": true,
    "delayBetweenMessages": 60
  }'
```

**Parâmetros:**
- `targetQuality`: 
  - `"none"` = Apenas leads SEM site
  - `"basic"` = Sem site + site básico
  - `"all"` = Todos os leads
- `autoSend`: 
  - `true` = Envia automaticamente
  - `false` = Apenas lista os leads
- `delayBetweenMessages`: Segundos entre cada mensagem (recomendado: 60-120s)

**Resposta:**
```json
{
  "success": true,
  "data": {
    "campaign": {
      "id": "campaign-uuid",
      "startedAt": "2025-10-04T10:00:00Z",
      "config": { ... }
    },
    "leads": {
      "total": 30,
      "noWebsite": 20,
      "basicWebsite": 8,
      "professionalWebsite": 2
    },
    "messages": {
      "scheduled": 20,
      "sent": 0,
      "failed": 0
    },
    "status": "sending"
  }
}
```

### 4. Monitorar Campanha

```bash
curl https://tecnopubli-api.xerifegomes.workers.dev/api/crm/campaign/campaign-uuid
```

**Resposta:**
```json
{
  "success": true,
  "data": {
    "campaign": { ... },
    "leads": { ... },
    "messages": {
      "scheduled": 20,
      "sent": 15,
      "failed": 0
    },
    "status": "sending"
  }
}
```

---

## 📱 Templates de Mensagem

O sistema usa 3 templates automáticos baseados na qualidade do site:

### 1. Sem Site (`none`)
```
Olá! 👋

Encontrei o *[Nome do Negócio]* no Google Maps e notei que vocês 
ainda não têm um site profissional.

Sou da *Tecnopubli*, agência especializada em criar sites 
ultra-rápidos e responsivos para [categoria] em [cidade].

📱 Sites que funcionam perfeitamente em celular
⚡ Carregamento super rápido
🎨 Design profissional e moderno
💰 Investimento acessível

Posso te mostrar alguns exemplos do nosso trabalho?
```

### 2. Site Básico (`basic`)
```
Olá! 👋

Vi o site do *[Nome do Negócio]* e tenho algumas sugestões 
que podem ajudar a atrair mais clientes!

Sou da *Tecnopubli*, especializada em modernizar sites para 
[categoria] em [cidade].

✨ Modernização visual
📱 Otimização para celular
🚀 Velocidade de carregamento
📈 SEO e Google

Quer conversar sobre como melhorar a presença digital do seu negócio?
```

### 3. Site Profissional (`professional`)
```
Olá! 👋

Parabéns pelo site do *[Nome do Negócio]*! Está muito bom! 🎉

Sou da *Tecnopubli* e podemos ajudar a atrair ainda mais clientes através de:

📊 Marketing Digital
🎯 Google Ads otimizado
📱 Gestão de Redes Sociais
📈 SEO avançado

Seu negócio já está bem posicionado, podemos potencializar ainda mais!

Topa uma conversa rápida?
```

---

## 🗄️ Banco de Dados

### Aplicar Schema

```bash
# Desenvolvimento local
wrangler d1 execute tecnopubli-db-prod --file=./migrations/crm-schema.sql --local

# Produção
wrangler d1 execute tecnopubli-db-prod --file=./migrations/crm-schema.sql
```

### Tabelas Criadas

- **crm_leads** - Leads coletados com análise de website
- **crm_campaigns** - Campanhas ativas e completas
- **crm_messages** - Histórico de mensagens enviadas
- **crm_responses** - Respostas recebidas dos leads

### Consultas Úteis

```sql
-- Ver leads sem site não contatados
SELECT name, phone, city, rating 
FROM crm_leads 
WHERE website_quality = 'none' AND contacted = 0
ORDER BY rating DESC
LIMIT 10;

-- Estatísticas da última campanha
SELECT * FROM v_campaign_stats 
ORDER BY started_at DESC 
LIMIT 1;

-- Leads que responderam interessados
SELECT l.name, l.phone, r.message, r.received_at
FROM crm_leads l
JOIN crm_responses r ON r.lead_id = l.id
WHERE r.is_interested = 1
ORDER BY r.received_at DESC;
```

---

## ⚙️ Configuração

### Variáveis de Ambiente (wrangler.toml)

```toml
# Google Places API (busca de leads)
GOOGLE_PLACES_API_KEY = "sua-api-key"

# Google Sheets (validação de localizações)
GOOGLE_SHEETS_API_KEY = "sua-api-key"
GOOGLE_SHEETS_SPREADSHEET_ID = "id-da-planilha"
GOOGLE_SHEETS_SHEET_NAME = "Locations"
```

### Sessão WhatsApp Web

A sessão do WhatsApp é salva em:
```
./baileys-crm-session/
```

**Importante:**
- Faça backup regular desta pasta
- Se perder, precisará escanear QR Code novamente
- Não compartilhe esses arquivos (credenciais de acesso)

---

## 📊 Dashboard React

### Componente Principal

```tsx
import { CRMDashboard } from '@/components/dashboard/CRMDashboard'

function AdminPage() {
  return (
    <div>
      <CRMDashboard />
    </div>
  )
}
```

### Abas do Dashboard

1. **🔍 Buscar Leads**
   - Formulário: cidade, estado, tipo de negócio
   - Resultados com filtros por qualidade de site
   - Visualizar detalhes de cada lead

2. **🚀 Campanhas**
   - Criar nova campanha
   - Listar campanhas ativas
   - Estatísticas em tempo real

3. **📱 WhatsApp**
   - Conectar/Desconectar
   - QR Code para login
   - Status da conexão

4. **📈 Relatórios**
   - Taxa de resposta
   - Leads convertidos
   - Performance por cidade/categoria

---

## 🛠️ Desenvolvimento Local

### Executar API

```bash
# Worker API
wrangler dev

# Acesse: http://localhost:8787
```

### Executar Frontend

```bash
npm run dev

# Acesse: http://localhost:3000
```

### Testar Endpoints

```bash
# Health check
curl http://localhost:8787/api/health

# Buscar leads (local)
curl -X POST http://localhost:8787/api/crm/search \
  -H "Content-Type: application/json" \
  -d '{"city":"Rio de Janeiro","state":"RJ","businessType":"restaurante"}'
```

---

## 🚨 Boas Práticas

### Evitar Ban do WhatsApp

1. **Delay entre mensagens**: Mínimo 60 segundos
2. **Limite diário**: Máximo 100-150 mensagens/dia
3. **Mensagens personalizadas**: Sempre usar templates com variáveis
4. **Horário comercial**: Enviar entre 9h-18h
5. **Não spam**: Enviar apenas para leads qualificados

### Compliance e Privacidade

1. **LGPD**: Obter consentimento antes de contato
2. **Opt-out**: Permitir que leads peçam para parar
3. **Dados sensíveis**: Não armazenar informações desnecessárias
4. **Backup**: Fazer backup regular do banco de dados

---

## 📈 Métricas de Sucesso

### Taxa de Resposta Esperada

- **Sem site**: 10-15% (alta prioridade)
- **Site básico**: 5-8%
- **Site profissional**: 2-5%

### Conversão Esperada

- **Lead → Resposta**: 10%
- **Resposta → Interessado**: 30%
- **Interessado → Cliente**: 20%

---

## 🐛 Troubleshooting

### WhatsApp não conecta

```bash
# 1. Remover sessão antiga
rm -rf ./baileys-crm-session

# 2. Reiniciar API
wrangler dev

# 3. Obter novo QR Code
curl -X POST http://localhost:8787/api/crm/whatsapp/init
```

### Leads não encontrados

- Verifique se Google Places API está ativa
- Valide API key no wrangler.toml
- Tente com cidades maiores primeiro

### Mensagens não enviam

- Confirme que WhatsApp está conectado
- Verifique formatação do telefone (deve ter +55)
- Reduza delay entre mensagens (pode estar muito rápido)

---

## 🎯 Roadmap

- [ ] Adicionar suporte a imagens nas mensagens
- [ ] Sistema de follow-up automático
- [ ] Análise de sentimento nas respostas (IA)
- [ ] Integração com CRM externo (RD Station, HubSpot)
- [ ] App mobile para monitoramento
- [ ] Relatórios PDF exportáveis

---

## 💬 Suporte

- **Documentação**: Este arquivo
- **Issues**: GitHub Issues
- **Email**: dev@3mdrgroup.com

---

**Desenvolvido com ❤️ pela Tecnopubli**  
*CRM Simplificado - Busca Inteligente + WhatsApp Gratuito*
