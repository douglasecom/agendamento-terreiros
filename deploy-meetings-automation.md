# 🚀 Deploy Automatic Meeting Generation

## Passo 1: Deploy da Edge Function

Execute no terminal (na raiz do projeto):

```bash
supabase functions deploy generate-meetings
```

**Resultado esperado:**
```
Deploying function generate-meetings...
Function generate-meetings deployed successfully.
Function URL: https://YOUR_PROJECT_REF.supabase.co/functions/v1/generate-meetings
```

## Passo 2: Configurar Cron Job

### Opção A: Via SQL Editor no Painel Supabase

1. Acesse seu painel Supabase
2. Vá em **Database** → **SQL Editor**
3. Execute o seguinte SQL (substitua os valores):

```sql
-- Enable pg_cron extension
CREATE EXTENSION IF NOT EXISTS pg_cron;

-- Schedule the cron job (SUBSTITUA OS VALORES ABAIXO)
SELECT cron.schedule(
  'generate-meetings-daily',
  '0 2 * * *',
  $$
  SELECT net.http_post(
    url:='https://SEU_PROJECT_REF.supabase.co/functions/v1/generate-meetings',
    headers:='{"Content-Type": "application/json", "Authorization": "Bearer SUA_SERVICE_ROLE_KEY"}'::jsonb,
    body:='{}'::jsonb
  );
  $$
);
```

### Opção B: Via Migração (Recomendado)

1. Edite o arquivo `supabase/migrations/create_meetings_cron_job.sql`
2. Substitua `YOUR_PROJECT_REF` e `YOUR_SERVICE_ROLE_KEY` pelos valores reais
3. Execute: `supabase db push`

## Passo 3: Teste Manual

Teste se a função está funcionando:

```bash
curl -X POST 'https://SEU_PROJECT_REF.supabase.co/functions/v1/generate-meetings' \
  -H 'Authorization: Bearer SUA_SERVICE_ROLE_KEY' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

**Resposta esperada:**
```json
{
  "success": true,
  "message": "Geração de reuniões concluída com sucesso",
  "reunioesCriadas": 5,
  "reunioesJaExistentes": 15,
  "totalVerificadas": 20,
  "timestamp": "2025-01-08T15:30:00.000Z"
}
```

## Passo 4: Verificar Cron Job

Para verificar se o cron job foi criado:

```sql
SELECT * FROM cron.job WHERE jobname = 'generate-meetings-daily';
```

## Passo 5: Monitoramento

### Ver logs da Edge Function:
1. Painel Supabase → **Edge Functions** → **generate-meetings** → **Logs**

### Ver execuções do cron job:
```sql
SELECT * FROM cron.job_run_details 
WHERE jobid = (SELECT jobid FROM cron.job WHERE jobname = 'generate-meetings-daily')
ORDER BY start_time DESC 
LIMIT 10;
```

## 🔧 Valores que você precisa substituir:

- **SEU_PROJECT_REF**: Encontre em Project Settings → General → Reference ID
- **SUA_SERVICE_ROLE_KEY**: Encontre em Project Settings → API → service_role (secret)

## ✅ Resultado Final

Após completar esses passos:
- ✅ Edge Function deployada e funcionando
- ✅ Cron job executando diariamente às 2h UTC
- ✅ Reuniões sendo criadas automaticamente
- ✅ Sistema totalmente automatizado

A partir de agora, o sistema criará automaticamente as próximas 20 reuniões seguindo o padrão estabelecido, sem necessidade de intervenção manual!