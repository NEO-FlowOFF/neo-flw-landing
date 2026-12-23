<!-- markdownlint-disable MD003 MD007 MD013 MD022 MD023 MD025 MD029 MD032 MD033 MD034 -->
# NEXTSTEPS.md — Roadmap Operacional & Checklist de Engenharia

```text
============================================================
              NEO-FLW-LANDING · ROADMAP & STATUS
============================================================
Status: ATIVO & SINCRONIZADO
Runtime: Astro static + Cloudflare Pages Functions + FlowPay
Domínio Canônico: https://neoflowoff.agency
Última Atualização: 2026-12-19
============================================================
```

Este documento registra o status auditável de cada trilha do ecossistema `neo-flw-landing`,
separando o que já foi **concluído e publicado**, o que está em **propagação/monitoramento**
e os **próximos passos de arquitetura**.

---

## Legenda de Status
- `[x]` **CONCLUÍDO / DEPLOYADO:** Implementado, testado e em produção na Cloudflare Pages.
- `[•]` **EM MONITORAMENTO / PROPAGAÇÃO:** Deployado em produção; aguardando telemetria dos painéis de terceiros (Meta / TikTok).
- `[ ]` **BACKLOG / PRÓXIMO PASSO:** Especificado e pronto para ciclo futuro de desenvolvimento.

---

## 1. Trilha de Ads, Pixels & Feeds de Catálogo

- [x] **1.1. Feeds Automatizados de Catálogo (Meta & TikTok):**
  - Script [`scripts/generate_feeds.py`](file:///Users/nettomello/neomello/NEO-FlowOFF/neo-flw-landing/scripts/generate_feeds.py) executado a cada build.
  - Meta Commerce Manager Feed: [`public/meta_catalog_feed.csv`](file:///Users/nettomello/neomello/NEO-FlowOFF/neo-flw-landing/public/meta_catalog_feed.csv) formatado com `fb_product_category: 503254` e `google_product_category: 503254` (`Business & Industrial > Business Services`).
  - TikTok Ads Generic Catalog Feed: [`public/tiktok_generic_catalog_feed.csv`](file:///Users/nettomello/neomello/NEO-FlowOFF/neo-flw-landing/public/tiktok_generic_catalog_feed.csv) com fallback de frete *Not applicable*, `condition: new` e `id` canônico.
- [x] **1.2. Auditoria e Resolução do Relatório de Erros da Meta:**
  - Inspecionado [`docs/full_errors_for_feed_upload-2026-08-22-135700.xlsx`](file:///Users/nettomello/neomello/NEO-FlowOFF/neo-flw-landing/docs/full_errors_for_feed_upload-2026-08-22-135700.xlsx).
  - 0 erros bloqueantes no Commerce Manager; avisos de categoria textual sanados com o ID numérico `503254`.
- [x] **1.3. Correção de Diagnóstico Crítico do TikTok Pixel:**
  - Inclusão do parâmetro `content_id` no **nível raiz** do payload do `ttq.track` com o ID Canônico do Catálogo (`SERVICO-...` / `PLANO-...`).
  - Ativação de cookies primários (`ttq.enableCookie()`) no snippet global do [`src/layouts/Base.astro`](file:///Users/nettomello/neomello/NEO-FlowOFF/neo-flw-landing/src/layouts/Base.astro) para Advanced Matching.
  - Implementação dos eventos completos do funil: `ViewContent` (ao carregar), `AddToCart` e `InitiateCheckout` (ao clicar em Pagar via PIX), e `Contact` / `Lead` (ao clicar no WhatsApp de fechamento).
- [•] **1.4. Monitoramento da Telemetria TikTok & Meta Events Manager:**
  - Aguardar a janela de propagação dos novos eventos disparados em `neoflowoff.agency` para confirmação da queda das sinalizações de diagnóstico no painel do TikTok Ads.
- [x] **1.5. Mapa Canônico de Rastreabilidade UTM:**
  - Criado o documento soberano [`docs/UTM_MAP.md`](file:///Users/nettomello/neomello/NEO-FlowOFF/neo-flw-landing/docs/UTM_MAP.md) com todas as 10+ tags de rastreamento de WhatsApp (`[utm:home-hero]`, `[utm:checkout-<slug>]`, `[utm:plano-<slug>]`, etc.).
  - Mencionadas e fixadas as referências obrigatórias nas diretrizes de agentes em [`AGENTS.md`](file:///Users/nettomello/neomello/NEO-FlowOFF/neo-flw-landing/AGENTS.md) e [`GEMINI.md`](file:///Users/nettomello/neomello/NEO-FlowOFF/neo-flw-landing/GEMINI.md).
- [x] **1.6. Expansão Comercial (`Site Start` e `Site Profissional`):**
  - Adicionados `/checkout/site-start/` (`R$ 1.250,00` / `5× R$ 250`) e `/checkout/site-profissional/` (`R$ 2.075,00` / `5× R$ 415`) em [`src/data/catalog.json`](file:///Users/nettomello/neomello/NEO-FlowOFF/neo-flw-landing/src/data/catalog.json), com conversão via WhatsApp (`5562982744565`), filtro `Sites & Web` em `/servicos/`, Open Graph individual e `14` itens nos feeds CSV e `sitemap.xml`.

---

## 2. Trilha de Checkout & Pagamentos FlowPay

- [x] **2.1. Conexão Direta dos 12 Checkouts Compartilháveis FlowPay:**
  - Links cadastrados em [`src/data/catalog.json`](file:///Users/nettomello/neomello/NEO-FlowOFF/neo-flw-landing/src/data/catalog.json) no campo `flowpay_url`.
  - Botão primário `.detail-action--primary` em `/checkout/<slug>` e `/planos/<slug>` adaptado para abrir o checkout seguro da FlowPay em nova aba (`target="_blank"`), disparando `AddToCart` e `InitiateCheckout`.
- [x] **2.2. Botão de Ativação PIX no Access Gate:**
  - Inclusão do botão `Adquirir Chave de Ativação via PIX (FlowPay)` no `#access-gate-block` da página [`/conectar-whatsapp/`](file:///Users/nettomello/neomello/NEO-FlowOFF/neo-flw-landing/src/pages/conectar-whatsapp.astro) apontando para o checkout `https://app.flowpay.cash/checkout/8ab89a0712f3d6fb`.
- [ ] **2.3. Webhook de Conciliação Server-Side FlowPay (Próximo Passo):**
  - Implementar endpoint autoritativo (ex: `functions/api/flowpay/webhook.js` encaminhando para o backend de mensageria) que recebe a confirmação de pagamento PIX e emite automaticamente a chave assinada (`flw_auth_<uuid>`) por e-mail/WhatsApp para o cliente.

---

## 3. Trilha de Gate de Acesso & Conector WhatsApp WABA

- [x] **3.1. Access Gate em `/conectar-whatsapp/`:**
  - Bloqueio por padrão (`#access-gate-block`).
  - Leitura automática de query params (`?auth=...`, `?token=...`, `?key=...`) e persistência segura em `sessionStorage`.
  - Validação server-side via `POST /api/validate-key` com `WABA_GATE_SECRET` configurado no Cloudflare Pages e verificado em produção (`2026-12-18`, `HTTP 200`).
- [x] **3.2. Validação Rigorosa de Display Name (Nome de Exibição WABA):**
  - Regra de validação pré-Meta no front-end bloqueando acentos, caracteres especiais, emojis, all-caps e termos proibidos (ex: `teste`, `suporte`, `admin`, `waba`), prevenindo rejeição #2388138 da Meta.
- [x] **3.3. Embedded Signup & Meta Login for Business:**
  - Config ID canônico `1322930417561011` carregado de `config.json`.
  - Adapter server-side em `functions/api/meta/embedded-signup.js` encaminhando code com política fail-closed.
- [x] **3.4. Arquitetura e Esquemas de WhatsApp Flow JSON (Meta Spec v5.1):**
  - Guia técnico completo de arquitetura em [`docs/whatsapp/FLOW_JSON_GUIDE.md`](file:///Users/nettomello/neomello/NEO-FlowOFF/neo-flw-landing/docs/whatsapp/FLOW_JSON_GUIDE.md).
  - 3 esquemas Flow JSON prontos para importação no Meta WhatsApp Manager (App `NEØFLW ENGINE:one` `1500002841696407`):
    - [`flow_qualificacao_sdr.json`](file:///Users/nettomello/neomello/NEO-FlowOFF/neo-flw-landing/docs/whatsapp/flows/flow_qualificacao_sdr.json) (Qualificação comercial e SDR IA)
    - [`flow_agendamento_reuniao.json`](file:///Users/nettomello/neomello/NEO-FlowOFF/neo-flw-landing/docs/whatsapp/flows/flow_agendamento_reuniao.json) (Agendamento de reuniões e conferências)
    - [`flow_checkout_servico.json`](file:///Users/nettomello/neomello/NEO-FlowOFF/neo-flw-landing/docs/whatsapp/flows/flow_checkout_servico.json) (Seleção de serviços do catálogo comercial NEØ)

---

## 4. Trilha de SEO, AEO & Posicionamento Global

- [x] **4.1. Remoção de Limitações Locais:**
  - Retiradas amarras regionais ("Goiânia") de todas as meta tags, JSON-LD Schema.org, textos da home, páginas de serviço e [`public/llms.txt`](file:///Users/nettomello/neomello/NEO-FlowOFF/neo-flw-landing/public/llms.txt).
  - Configuração do Schema.org com `areaServed: ["Brasil", "Global"]`.
- [x] **4.2. Resolução de Code Review Sourcery (PR #4):**
  - Correção de fallback no Access Gate, remoção de placeholder em `tiktok-shop.astro` e conformidade da hierarquia Schema.org (`ListItem.item`) em `servicos.astro`.
  - PR #4 mergeado com sucesso na branch `main`.
- [x] **4.3. Ticker Editorial `TOP TELENOTÍCIAS`:**
  - Expandido na home com 5 fatos auditáveis ativos (App Meta `NEØFLW ENGINE:one`, Tech Provider WhatsApp, Instagram Business API, TikTok Shop e Infraestrutura Comercial).

---

## 5. Trilha de Inovação & Backlog Arquitetural

- [ ] **5.1. Chat IA no Site (Drawer Inline no Menu Hambúrguer):**
  - Adotar formato `Drawer Inline` dentro do menu móvel (sem floating widget invasivo e sem afetar métricas de LCP).
  - Chamada via backend próprio para OpenAI (sem expor API key no bundle estático).
  - Handoff direto para WhatsApp comercial `+55 62 98274-4565`.
- [ ] **5.2. Instagram Business API & Direct Messages:**
  - Webhooks de mensagens diretas (DMs), menções e comentários vinculados ao App ID `1500002841696407` e conta `17841408872279531`.
  - Roteamento automatizado de leads qualificados para Agentes SDR IA.
- [ ] **5.3. Painel Autenticado SaaS (`app.neoflowoff.agency`):**
  - Especificação de autenticação, RBAC, Central de Treinamento de Agentes e monitoramento de conversas com isolamento multi-tenant.

---

## 6. Critérios de Conclusão (Definition of Done)

Para qualquer alteração futura neste repositório:
1. `pnpm run build` deve compilar 23 páginas estáticas (22 rotas públicas + `404.html`) sem erros.
2. `./node_modules/.bin/stylelint 'src/styles/**/*.css'` deve passar sem alertas de CSS.
3. Feeds de catálogo (`meta_catalog_feed.csv` e `tiktok_generic_catalog_feed.csv`) devem ser gerados com 14 itens sincronizados (4 planos + 10 serviços).
4. Suíte de testes server-side (`node --test tests/data-deletion-and-ssr.test.js tests/embedded-signup-storage.test.js tests/meta-webhook.test.js`) deve passar 100% dos testes.
5. Deploy publicado via `make deploy` na Cloudflare Pages.

## 7. Atualização Operacional · 2026-12-22

- [x] **Consentimento e privacidade (`e5f7d3d`, `728217c`, deploy `ad49982a`):**
  - Banner e gate de medição `neo_consent_v1` ativos em `Base.astro`.
  - Controles de status e revogação de consentimento publicados em `/privacy/`.
  - `Purchase` e `CompletePayment` disparados por query string removidos de `dist/`.
  - `eventID` compartilhado nos eventos Pixel (`checkout/[slug].astro`, `planos/[slug].astro`).
- [x] **FlowPay em produção (service-node mode via Cloudflare Pages + D1):**
  - Regra WAF `FLOWPAY-P0-LEGACY-LOCKDOWN` ajustada sem reativar Railway.
  - `12/12` links PIX à vista retornando `HTTP 200` (incluindo WABA `8ab89a0712f3d6fb`).
  - Cadastro, onboarding e admin bloqueados (`403`/`404`); `NEXUS_WEBHOOK_SECRET` alinhado.
  - Parcelamento confirmado indisponível — `Site Start` e `Site Profissional` permanecem com contratação via WhatsApp (`5562982744565`).
- [x] **Identidade de contato e número oficial:**
  - E-mail unificado para `neo@neoprotocol.org`.
  - `5562982744565` confirmado em 100% da landing, alinhado à WABA `1088669770361448` / Phone ID `1257496907454505` (`+55 62 8274-4565`, Coexistence ativo).
- [ ] **Backlog de tracking não-bloqueante (registrado em `2026-12-22`):**
  - Diferenciar clique de contato (`Contact`) de `Lead` efetivamente capturado.
  - Provar deduplicação server-side Pixel + CAPI com o mesmo `event_id`.
  - Validar `FLOWPAY:PAYMENT_RECEIVED → Meta Purchase` somente após transação PIX real.
  - Mapear `Schedule` somente após agendamento confirmado.

## 8. Atualização Operacional · 2026-12-23

- [x] **Filtro de catálogo em `/servicos/`:** `midia`/`trafego` movido antes de `meta` em `src/pages/servicos.astro` para que `gestao-trafego-meta-ads` apareça na aba **Mídia & Performance**.
- [x] **Desindexação e reposicionamento de `/conectar-whatsapp/`:** adicionado `noindex, nofollow`, removido do `public/sitemap.xml` (preservando `/checkout/api-whatsapp/` indexada) e reposicionado o Access Gate como **acesso por convite para clientes ativos** (WhatsApp primário + FlowPay secundário para ativação avulsa).
- [ ] **Avaliar superfície dedicada para Embedded Signup:** verificar se há outra landing/subdomínio no workspace `NEO-FlowOFF/` mais adequado para hospedar o fluxo `/conectar-whatsapp/` fora do catálogo principal.
- [ ] **Preparação pré-App Review (`1322930417561011`):** adicionar `sessionInfoVersion: '3'` em `src/scripts/meta-signup.ts` e `POST /{waba_id}/subscribed_apps` automático em `neo-provider-messaging/src/meta-embedded-signup.ts`.

```text
────────────────────────────────────────────────────────────
NEO-FLW-LANDING · SISTEMA DE INFRAESTRUTURA & IA COMERCIAL
────────────────────────────────────────────────────────────
```
