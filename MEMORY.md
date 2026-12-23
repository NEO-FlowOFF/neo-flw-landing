<!-- markdownlint-disable MD003 MD007 MD013 MD022 MD023 MD025 MD029 MD032 MD033 MD034 -->
# neøflow.agency Landing Memory

```text
Status: ACTIVE
Scope: repository-local
Last reviewed: 2026-12-19
```

## Current Decisions

- Marca pública exibida: **`neøflow.agency`** (`neoflowoff.agency` mantido apenas para URLs, domínio, SEO e e-mail).
- Entidade legal vigente: **`Neo:One INOVA Simples (I.S.)`** — **CNPJ: `68.729.237/0001-41`** (`Desenvolvimento e licenciamento de programas de computador customizáveis`; substitui razão social e CNPJ legados).
- Contato WhatsApp oficial: **`+55 62 98274-4565`** (`wa.me/5562982744565`); registro exibido na WABA Meta: **`+55 62 8274-4565`** (`neoone`).
- Business Portfolio Meta ativo (novo CNPJ): **`Neo:one INOVA Simples I.S`** (`966747715317311`), com System User `neonode` (`61597599541076`, Full access) em `Neo:One Page - I.s.`, `ADS Agentic`, `NEØFLW ENGINE:one` (`1500002841696407`), Pixels/Datasets (`2051453138833455`), conta WhatsApp `Neo:one INOVA Simples I.S` e Messaging account `neoone` (Phone Number ID `1257496907454505`, `asset_id=1088669770361448`).
- Business Portfolio Meta legado: **`Flowoff Agency`** (`227957544965390`), proprietário da página `Neoflw Agency` e do Instagram `@neoflw.agency` (`17841408872279531`), já conectado ao WhatsApp `neoone`.
- Catálogo Meta / WhatsApp Manager: **`neøflow.agency — Serviços e Planos`** criado em `966747715317311` (`Professional services`), conectado ao `neoone` (`1088669770361448`) e alimentado por `https://neoflowoff.agency/meta_catalog_feed.csv` (14 itens: 4 planos + 10 serviços).
- App de Ads / CAPI: **`NEØFLW // Ads Manager`** (`470678155999569`) separado do `NEØFLW ENGINE:one` para envio server-side (CAPI) ao Dataset/Pixel `2051453138833455`.
- App ID canônico Meta: `1500002841696407` (`NEØFLW ENGINE:one`), com avaliação anual e renovação de acesso a dados aprovadas.
- Instagram Business API Account ID: `17841408872279531` (owned by `227957544965390`).
- Graph API public SDK version: `v25.0`.
- Facebook Login for Business Configuration ID: `1322930417561011`.
- Legal/App Review public pages are `/privacy/`, `/terms/` and `/excluir-dados/`.
- Catálogo unificado em `/servicos/` e página institucional em `/sobre/`.
- Nó canônico no ecossistema Neo Protocol: `NEO_PROTOCOL.md`.
- Rastreamento UTM obrigatório em todos os CTAs externos (`wa.me`) e feeds de anúncios.
- Data Deletion callback remains in this repo at `/api/meta/data-deletion`.
- Embedded Signup adapter is forward-only to `neo-provider-messaging`.
- Canonical webhook belongs to `https://whatsapp.neoflowoff.agency/webhook`.
- Separate catalog feeds (`meta_catalog_feed.csv` and `tiktok_generic_catalog_feed.csv`) are generated on build using `scripts/generate_feeds.py`.
- Catalog IDs (such as `SERVICO-API-WHATSAPP`) are unaccented and aligned across catalog.json, pixel events, and feeds for 100% matching.
- WABA Display Name is strictly validated before starting FB.login on `/conectar-whatsapp/` (no special characters/accents/emojis, no all-caps, no forbidden words like "atendimento", "teste") to prevent suspension (issue #2388138).

## Removed Responsibilities

The landing must not:

- Exchange Embedded Signup authorization codes with Graph API.
- Store Meta tokens in KV or local vaults.
- Own WhatsApp send/template operations.
- Process the canonical Meta webhook.
- Expose System User tokens, WhatsApp access tokens or app secrets to browser code.

## Operational Notes

- `META_EMBEDDED_SIGNUP_FORWARD_URL` is configured in `wrangler.jsonc`.
- `META_EMBEDDED_SIGNUP_FORWARD_SECRET` is a Cloudflare Pages secret.
- DNS and public `/health` prove ingress, not WhatsApp readiness.
- After Meta propagation, confirm that the phone leaves the
  `Offline`/`ON_PREMISE` legacy or Cloud API-incompatible state and has a
  verification status compatible with Cloud API. Then send a real inbound
  message and require `inbound_received` in Railway logs for
  `neo-provider-messaging` before declaring the runtime ready.
- If the state persists, release or recreate the asset, or use a backup SIM.
  Do not add a frontend workaround to the landing.
- Follow `../../neo-growth-system/CONTEXT.md` and
  `../../neo-growth-system/NEXTSTEPS.md` for the operational source of truth.

## Operational Snapshot — 2026-12-22

- **Consent & Privacy:** `neo_consent_v1` banner/gating and `/privacy/` revocation
  controls deployed on Cloudflare Pages (`ad49982a`, commits `e5f7d3d`, `728217c`);
  forgeable URL-param `Purchase`/`CompletePayment` removed; `eventID` added to
  Pixel calls.
- **FlowPay (service-node mode, Cloudflare Pages + D1):** `FLOWPAY-P0-LEGACY-LOCKDOWN`
  updated without reactivating Railway; `12/12` PIX à vista links return `HTTP 200`;
  public signup/onboarding/admin remain blocked (`403`/`404`); `NEXUS_WEBHOOK_SECRET`
  aligned. Installments are unavailable — `Site Start` and `Site Profissional`
  convert strictly via WhatsApp (`5562982744565`).
- **Contact & Meta alignment:** unified contact email is `neo@neoprotocol.org`.
  Landing phone `5562982744565` matches WABA `1088669770361448` / Phone ID
  `1257496907454505` (`+55 62 8274-4565`, `is_on_biz_app=true`,
  `code_verification_status=NOT_VERIFIED`, display name pending). Synthetic Meta
  `messages v25.0` webhook verified end-to-end (`event_id=29d86b49`); real inbound
  is pending Coexistence sync (`smb_message_echoes` / `smb_app_state_sync`).
- **Non-blocking tracking backlog:** distinguish `Contact` click from captured
  `Lead`; verify server-side Pixel+CAPI `event_id` deduplication; validate
  `FLOWPAY:PAYMENT_RECEIVED → Meta Purchase` on a real payment; emit `Schedule`
  only after confirmed booking.
