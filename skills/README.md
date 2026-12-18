# 🛠️ Skills IWARY GROUP

Última actualización: 18 diciembre 2026

## 📊 Resumen

| Métrica | Valor |
|---|---|
| Total skills | 244 |
| Operativas (ready) | 188 (77%) |
| Necesitan setup | 56 (23%) |
| Ubicación | /root/.openclaw/workspace/skills/ (compartidas) |
| Agente: Gasbot | 🗑️ ELIMINADO |

## ⚠️ NOTA TÉCNICA IMPORTANTE

Las 200 skills del workspace están en un directorio compartido:
```
/root/.openclaw/workspace/skills/
```

Todas son accesibles por cualquier agente (Frida, Sophio vía helper, etc.).
No hay segregación física de skills por agente.

La "asignación" de skills a agentes es **CONCEPTUAL**:
- Skills que Frida debe ejecutar **LOCALMENTE** vía `local_llm_helper.sh` (ahorro)
- Skills que Frida debe ejecutar en **NUBE** (requieren APIs externas)

## 🤖 Skills para Ejecución LOCAL (vía Sophio/local_llm_helper.sh) — 155 skills

Estas skills **NO requieren APIs externas** y deben ejecutarse localmente para ahorrar costos.

### Top 15 Skills Locales

| # | Skill | Función | Por qué local |
|---|---|---|---|
| 1 | accounting | Contabilidad | Procesa archivos locales |
| 2 | pdf | Procesamiento PDF | Local, sin APIs |
| 3 | pdf-ocr-extractor | Extracción OCR | Local con Ollama |
| 4 | postgres-tool | PostgreSQL | Queries a DB local |
| 5 | odoo | Gestión ERP | Conecta a Odoo local |
| 6 | odoo-reporting | Reportes Odoo | Datos locales |
| 7 | oo-odoo | Integración Odoo | Local |
| 8 | oo-documenso | Firma electrónica | Local |
| 9 | oo-n8n | Automatización n8n | Local |
| 10 | analytics | Análisis datos | Local |
| 11 | invoice-gen | Generador facturas | Local |
| 12 | hr-policy-generator | Políticas RRHH | Local |
| 13 | consulting-proposal | Propuestas | Local |
| 14 | market-research | Investigación | Local |
| 15 | project-management | Gestión proyectos | Local |

### Lista Completa de Skills Locales (155)

<details>
<summary>Ver todas las 155 skills</summary>

accounting, ad-creative, afrexai-agency-command-center, afrexai-pricing-strategy, afrexai-rfp-responder, afrexai-rfp-response-generator, afrexai-sales-funnel-engine, agency, agent-phone-call-debrief, agile-toolkit, ah-scrum-master, ai-customer-service, ai-video-generation, amazon-listing-optimizer, analytics, apify-lead-generation, asana, asana-agent-skill, call-center, clawdbot-crm-skill, client-flow, cloudflare-toolkit, coaching-consulting-launch-kit, coingecko-api, cold-email, competitor-analysis, consulting, consulting-proposal, content-strategy, copywriting, crm, crm-in-a-box, cro, crypto-skill, customer-support, deposit-settlement, deskcrew-support, digital-product-listing, doctorclaw-client-follow-up, dropshipping, ecommerce, ecommerce-gmail-customer-service, ecommerce-product-assets, edgrapi-gov, emails, empiriolabs-ocr, exclusion-review, extract-youtube-transcript, fal-ai-voice-video, ffmpeg, funnel-platform-picker, gantt-craft, govgazette, grant-proposal-drafter, grant-writing-coach, hermes-agent, hr-policy-generator, image-to-video, instagram-marketing, instagram-reels-script, instagram-scraper, invoice-gen, jira, jiraandconfluence, kanban, landing-page, laosi-pdf-processor, leadership-strategy-playbook, marketing-plan, marketing-psychology, market-research, matchawards, maverick-notion-mcp, memory-never-forget, mexico-vat-precheck, mission-control, mu-excel-toolbox, n8n, notion, ocr-document, odoo, odoo-reporting, oo-documenso, oo-n8n, oo-odoo, oo-postiz, openai-whisper, openclaw-accounting, openclaw-aisa-media-gen, openclaw-listing-skill, openclaw-yatta-skill, opencr-skill, options-payoff-calculator, orderflow, paddleocr-doc-parsing, pdf, pdf-extraction, pdf-ocr-extraction, phone-call, phone-call-prep-brief, pipeworx-govcon-analyst, portfolio, postgres-tool, postiz, postiz-ext, postiz-social, pressmark-invoice-generation, pricing-strategy, product-research, project-management-2, project-management-assistant, property-turnover, property-valuation, proposal-writer-pro, proposal-writing-2, publicrecords-gov-tenders-and-grants, qwen3-free-tts, real-estate, real-estate-investing, realtor-transaction-fair-housing-checklist, reel-brand-playbook, remind, rfp-response-pack, sales-funnel-blueprint, scan-to-markdown, scraping-google-search-results, self-improving-agent, seo, server, shopify-section, skill-vetter, social-media-scheduler, stock-market, stock-market-dashboard, stock-market-pro, stocks, strategy, strategy-execution-levers, strategy-review, stripe-payment, technical-analysis-pro, tensorslab-video, text-to-image-free, thinking-frameworks, tiktok, tiktok-transcript, tiktok-trend-radar, trading, tradingcalc, trading-journal, travel, travel-cancellation-refund-decision, travel-itinerary-builder, travel-repeat-client-ladder, travel-trip-contingency-planning, trend, tts-cosyvoice, unusual-options-activity, vibe-trading, video-generation, viral-video-teardown-remake, voice, voice-edge-tts, web-search-searxng, woocommerce, wuritu-stock-technical-analysis, x-scraper, zendesk, zendesk-support, ziztu-viral-reels

</details>

## ☁️ Skills que Requieren APIs Externas (deben ir a Frida nube) — 47 skills

Estas skills **SÍ requieren APIs externas** y deben ejecutarse en Frida (nube).

### Top 15 Skills de API

| # | Skill | API Requerida |
|---|---|---|
| 1 | fal-ai-voice-video | fal.ai |
| 2 | ai-video-generation | fal.ai/Kling |
| 3 | instagram-marketing | Instagram API |
| 4 | instagram-reels-script | Instagram API |
| 5 | instagram-scraper | Instagram API |
| 6 | tiktok | TikTok API |
| 7 | tiktok-transcript | TikTok API |
| 8 | tiktok-trend-radar | TikTok API |
| 9 | stripe-payment | Stripe API |
| 10 | coingecko-api | CoinGecko |
| 11 | crypto-skill | CoinGecko |
| 12 | stock-market-dashboard | Polygon/Alpaca |
| 13 | video-generation | fal.ai |
| 14 | image-to-video | fal.ai |
| 15 | tensorslab-video | TensorsLab |

### Lista Completa de Skills de API (47)

<details>
<summary>Ver todas las 47 skills</summary>

accounting, ad-creative, ai-video-generation, apify-lead-generation, coingecko-api, competitor-analysis, crypto-skill, ecommerce, edgrapi-gov, emails, empiriolabs-ocr, extract-youtube-transcript, fal-ai-voice-video, image-to-video, instagram-marketing, instagram-reels-script, instagram-scraper, jpeng-helpdesk, jpeng-workflow-automation, n8n, notion, odoo-reporting, openclaw-aisa-media-gen, openclaw-yatta-skill, options-payoff-calculator, orderflow, phone-call, postiz, product-research, resend-mail, seo, shopify-section, social-media-scheduler, stock-market-dashboard, stripe-payment, tensorslab-video, tiktok, tiktok-transcript, tiktok-trend-radar, travel-itinerary-builder, unusual-options-activity, vibe-trading, video-generation, viral-video-teardown-remake, woocommerce, wuritu-stock-technical-analysis, ziztu-viral-reels

</details>

## 💰 Optimización de Costos (10 skills prioritarias)

Estas 10 skills generan más gasto en Frida nube y deben ejecutarse vía `local_llm_helper.sh`:

| # | Skill | Ahorro estimado/mes |
|---|---|---|
| 1 | pdf-extraction | $15 |
| 2 | ocr-document | $10 |
| 3 | paddleocr-doc-parsing | $8 |
| 4 | laosi-pdf-processor | $7 |
| 5 | mu-excel-toolbox | $6 |
| 6 | scan-to-markdown | $5 |
| 7 | postgres-tool | $4 |
| 8 | portfolio | $3 |
| 9 | tradingcalc | $2 |
| 10 | options-payoff-calculator | $2 |
| **TOTAL** | **$62/mes** |

## 🗑️ Gasbot Eliminado

- **Fecha:** 18 diciembre 2026
- **Razón:** No funcional, sin skills propias
- **Datos de gasolineras:** Conservados en `/workspace/gasolineras/`
- **Backup de DB:** `/root/.openclaw/agents/gasbot-backup.sqlite`

## 📝 Cómo Editar

1. Edita este archivo para actualizar el estado de skills
2. Agrega nuevas skills en la sección correspondiente
3. Marca el estado: ✅ Operativa / ⚠️ Necesita setup / ❌ No funciona

---

**IWARY HOLDING LLC © 2026**
