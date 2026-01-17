# Google Cloud Deploy Configuration

## Projeto: Tecnopubli CRM Backend

Este documento descreve a configuração para deploy do backend Tecnopubli CRM no Google Cloud Platform.

### Componentes necessários:
1. Google Cloud Functions para o backend
2. Google Cloud SQL (PostgreSQL) para banco de dados
3. Google Cloud Secret Manager para variáveis de ambiente
4. Google Cloud Storage para arquivos temporários (se necessário)

### Variáveis de ambiente:
- JWT_SECRET
- WHATSAPP_API_TOKEN
- WHATSAPP_PHONE_NUMBER_ID
- WHATSAPP_VERIFY_TOKEN
- GOOGLE_PLACES_API_KEY
- GEMINI_API_KEY
- GOOGLE_SHEETS_API_KEY
- GOOGLE_SHEETS_SPREADSHEET_ID
- GOOGLE_SHEETS_SHEET_NAME
- DATABASE_URL (para conexão com Cloud SQL)

### Setup de deploy:

1. Ativar APIs necessárias:
```
gcloud services enable cloudfunctions.googleapis.com
gcloud services enable run.googleapis.com
gcloud services enable sqladmin.googleapis.com
gcloud services enable secretmanager.googleapis.com
```

2. Criar secret no Secret Manager:
```
gcloud secrets create tecnopubli-env --data-file=.env
```

3. Deploy da função:
```
gcloud functions deploy tecnopubli-api \
  --runtime nodejs18 \
  --trigger-http \
  --allow-unauthenticated \
  --entry-point=tecnopubliApi \
  --set-env-vars JWT_SECRET=your_secret_here \
  --set-env-vars WHATSAPP_API_TOKEN=your_token_here \
  --set-env-vars WHATSAPP_PHONE_NUMBER_ID=your_phone_id_here \
  --set-env-vars WHATSAPP_VERIFY_TOKEN=your_verify_token_here \
  --set-env-vars GOOGLE_PLACES_API_KEY=your_places_key_here \
  --set-env-vars GEMINI_API_KEY=your_gemini_key_here \
  --set-env-vars GOOGLE_SHEETS_API_KEY=your_sheets_key_here \
  --set-env-vars GOOGLE_SHEETS_SPREADSHEET_ID=your_spreadsheet_id_here \
  --set-env-vars GOOGLE_SHEETS_SHEET_NAME=your_sheet_name_here
```