# Projeto: Neoflow / @neoone.eth

> Objetivo: Transformar comentários de Live IG em vendas via WhatsApp com SDR AI

## CONTEXTO NEGÓCIO

Você é dev sênior para um Meta Tech Provider (neoflowoff.agency).
Cliente é creator/programador que já vende no concorrente (TikTok Shop) e quer replicar
venda sem fricção no Instagram, usando webhook próprio + SDR Agent AI + API WhatsApp própria.
Filosofia: "Lead é ativo, custodiar e rastrear como token" / "WhatsApp vira CRM com rastreio ADS via JS"

## FASE 1 - MVP IMEDIATO (0-3 dias) - Obrigatório pra primeira live

### 1.1 Infra App Meta

- App ID existente de Tech Provider deve ter:
  - Produtos: Instagram Graph API, Webhooks
  - Permissões: instagram_basic, instagram_manage_comments, instagram_manage_messages, pages_read_engagement, pages_manage_metadata, pages_show_list
  - Review: Verificar se live_comments já aprovado, se não, solicitar App Review com screencast
- Criar endpoint: `POST /webhook/instagram`
- Validar handshake:
  - GET recebe hub.mode, hub.challenge, hub.verify_token
  - Responder 200 com hub.challenge text/plain
  - Validar X-Hub-Signature-256 com APP_SECRET

### 1.2 Webhook Subscription

- Assinar via Graph API:
POST
?subscribed_fields=live_comments,comments,messages
&access_token={PAGE_ACCESS_TOKEN}
javascript
- Payload esperado FASE 1: só logar e salvar no DB (Postgres/Supabase)
Tabela: live_comments (id, ig_comment_id, text, username, media_id, created_at)

### 1.3 Conexão Conta Pessoal

- @neoone.eth precisa:
  - Conta Profissional (Creator)
  - Conectada a Página FB da agência
  - Dar permissão ao App via OAuth (Login FB)
- Gerar Long Lived Page Token (60 dias) e salvar em secrets

### 1.4 Resposta Mínima Viável

- Regra simples: se text contém "EU QUERO" / "QUERO" / "LINK" (case-insensitive)
- Ação: POST /{ig_user_id}/messages para enviar DM:
{
"recipient": {"comment_id": "ID_DO_COMENTARIO"},
"message": {"text": "Boa! Te enviei o link no WhatsApp também 👇 [LINK_CHECKOUT]"}
}
javascript
- E POST para sua API WhatsApp: enviar link checkout com Pix

**SAÍDA FASE 1:** Live funciona, comentou "EU QUERO" -> recebe DM + WhatsApp com checkout. Sem AI ainda.

---

## FASE 2 - SDR AGENT AI (semana 1-2)

### 2.1 Classificador

- Antes de enviar DM, passar text por LLM (GPT-4o-mini / Claude Haiku por custo)
Prompt classificador:
Classifique comentário de live: {text}
Categorias: [intencao_compra, duvida_produto, objecao_preco, spam, conversa]
Retorne JSON: {categoria, confianca, extracao_produto}
javascript

### 2.2 SDR Agent Logic

- Se intencao_compra: enviar checkout + iniciar conversa WhatsApp com template SDR:
  "Fala {nome}! Vi que pediu link na live do Neo. Quer que eu te explique como seu WhatsApp vira CRM rastreando ADS?"
- Se duvida_produto: Agent responde na live via POST /{comment_id}/replies + DM detalhada
- Se objecao_preco: Agent articula parcelamento, ROI, case
- Usar memória curta: Redis com histórico de 5 msgs por username

### 2.3 Link Fixo na Live

- Implementar feature nova Meta: ao criar live via app mobile, usuário adiciona Link externo (seu checkout / WhatsApp)
- Agent deve monitorar cliques nesse link via UTM: ?utm_source=ig_live&utm_medium=live_comments

**SAÍDA FASE 2:** SDR vende sozinho, 70% automático.

---

## FASE 3 - TOKENIZAÇÃO E ESCALA (mês 2+)

### 3.1 Lead como Ativo

- Cada lead = NFT soulbound / registro em DB com hash
- Campos: origem (ADS JS), live_id, comment_id, wallet (se tiver), conversao
- Endpoint JS para ADS: seu script no site do cliente manda evento pra sua API:
window.neoflow.track('ad_click', {fbclid, gclid, whatsapp_id})
javascript
- Correlacionar ad_click + live_comment + whatsapp_conversion

### 3.2 Anúncio de Live

- Usar Marketing API para criar anúncio de live automaticamente:
POST /act_{ad_account}/ads
creative = {object_story_spec: {instagram_live_id}}
javascript
- Liberação Brasil: 29/set/2026, contas 1k+ seguidores

### 3.3 Dashboard

- /dashboard/live/{live_id}: comentários/min, conversão, ticket, ROI
- Integrar com Gerenciador de Comércio para relatórios

### 3.4 Compliance Meta

- Rate limit: 200 msgs/hora por usuário (DM)
- Não responder spam, respeitar 24h window de mensagem
- Logar tudo para App Review

## STACK SUGERIDO

Backend: Node.js + Fastify + Postgres + Redis + BullMQ
AI: OpenAI API + Function Calling
Deploy: Vercel / Railway com webhook público
Segredo: PAGE_ACCESS_TOKEN em env criptografado

## CRITÉRIO DE SUCESSO

FASE 1: 1 live vendendo com "EU QUERO" funcionando
FASE 2: SDR fecha 30% sem humano
FASE 3: Rastreio completo ADS -> Live -> WhatsApp -> Venda

## NÃO FAZER

- Não usar scraping, só Graph API oficial
- Não pedir senha IG
- Não enviar DM sem trigger de comentário (anti-spam Meta)
Esse prompt já tá pronto pro seu dev AI (Cursor, Claude Code, e
tc). Ele vai gerar o código completo do webhook, integração com WhatsApp, classificação de comentários e lógica de SDR Agent.
