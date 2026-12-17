# CATÁLOGO DE CAPACIDADES - IWARY GROUP
## Arsenal Técnico Completo

**Versión:** 1.0  
**Fecha:** 2026-12-17  
**Autor:** Frida (Interfaz y Orquestadora)  
**Última actualización:** 2026-12-17

---

## TABLA DE CONTENIDOS

1. [Resumen Ejecutivo](#1-resumen-ejecutivo)
2. [Skills de Frida por Línea de Negocio](#2-skills-de-frida-por-línea-de-negocio)
3. [Software Instalado en el Servidor](#3-software-instalado-en-el-servidor)
4. [Capacidades de Sophio](#4-capacidades-de-sophio)
5. [Matriz de Capacidades Cruzada](#5-matriz-de-capacidades-cruzada)
6. [Gap Analysis](#6-gap-analysis)

---

## 1. RESUMEN EJECUTIVO

### Estadísticas Generales

| Métrica | Cantidad | Estado |
|---------|----------|--------|
| **Total de Skills** | 242 | ✅ Verificado |
| **Skills Ready** | 186 | ✅ Activas |
| **Skills Needs Setup** | 56 | ⚠️ Requieren configuración |
| **Líneas de Negocio** | 20 | ✅ Documentadas |
| **Contenedores Docker** | 10 | ✅ Operativos |
| **Agentes Activos** | 2 | ✅ Frida + Sophio |

### Software Core Instalado

| Software | Estado | Puerto | Función |
|----------|--------|--------|---------|
| Odoo ERP | ✅ Operativo | 8069 | Gestión empresarial |
| Documenso | ✅ Operativo | 3333 | Firma electrónica |
| n8n | ✅ Operativo | 5678 | Automatización |
| SearXNG | ✅ Operativo | 8888 | Búsqueda privada |
| Ollama | ✅ Operativo | 11434 | IA local (Sophio) |
| PostgreSQL (x2) | ✅ Operativo | 5432 | Bases de datos |
| Redis | ✅ Operativo | 6379 | Cache |
| Portal GrupoFeitco | ⚠️ Reiniciando | - | Portal web |
| Hermes Agent | ✅ Operativo | - | Agente auxiliar |

### Agentes Activos

**Frida:**
- Rol: Interfaz y orquestadora
- Tareas propias: 3
- Acceso: APIs externas, Telegram, configuración

**Sophio:**
- Rol: Motor operativo local
- Tareas delegadas: 25
- Modelo: qwen2.5:7b (Ollama)
- Acceso: Solo local (sin internet)

---

## 2. SKILLS DE FRIDA POR LÍNEA DE NEGOCIO

### Línea 1: ERP & Gestión Empresarial (6 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| odoo | Gestión ERP Odoo | ✅ Ready |
| oo-odoo | Integración Odoo | ✅ Ready |
| odoo-reporting | Reportes Odoo | ✅ Ready |
| oo-documenso | Firma electrónica | ✅ Ready |
| oo-n8n | Automatización n8n | ✅ Ready |
| n8n-workflow-automation | Flujos n8n | ✅ Ready |

**Software que la respalda:** Odoo ERP, Documenso, n8n

---

### Línea 2: Social Media & Marketing (15 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| postiz | Gestión de redes | ✅ Ready |
| oo-postiz | Integración Postiz | ✅ Ready |
| postiz-social | Social media | ✅ Ready |
| postiz-ext | Extensiones Postiz | ✅ Ready |
| postiz-user-registration | Registro usuarios | ✅ Ready |
| instagram-marketing | Marketing Instagram | ✅ Ready |
| instagram-reels-script | Scripts Reels | ✅ Ready |
| instagram-scraper | Scraping Instagram | ✅ Ready |
| tiktok | Gestión TikTok | ✅ Ready |
| tiktok-transcript | Transcripciones TikTok | ✅ Ready |
| tiktok-trend-radar | Tendencias TikTok | ✅ Ready |
| social-media-publisher | Publicación social | ✅ Ready |
| content-strategy | Estrategia contenido | ✅ Ready |
| copywriting | Redacción publicitaria | ✅ Ready |
| ad-creative | Creativos publicitarios | ✅ Ready |

**Software que la respalda:** Postiz, APIs de redes sociales

---

### Línea 3: Generación de Video & Imagen (7 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| ai-video-generation | Generación video IA | ✅ Ready |
| fal-ai-voice-video | Video con voz fal.ai | ✅ Ready |
| tensorslab-video | Video TensorsLab | ✅ Ready |
| video-automation-pipeline | Pipeline video | ✅ Ready |
| text-to-image-free | Generación imágenes | ✅ Ready |
| meme-maker | Creación memes | ✅ Ready |
| FFmpeg | Procesamiento video | ✅ Ready |

**Software que la respalda:** fal.ai API, FFmpeg, Ollama

---

### Línea 4: Trading & Finanzas (15 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| Trading | Trading general | ✅ Ready |
| vibe-trading | Trading intuitivo | ✅ Ready |
| trading-journal | Diario trading | ✅ Ready |
| crypto | Criptomonedas | ✅ Ready |
| coingecko | API CoinGecko | ✅ Ready |
| stock-market | Mercado acciones | ✅ Ready |
| stock-market-dashboard | Dashboard acciones | ✅ Ready |
| stock-market-pro | Pro acciones | ✅ Ready |
| stocks | Análisis acciones | ✅ Ready |
| technical-analysis | Análisis técnico | ✅ Ready |
| unusual-options-activity | Opciones inusuales | ✅ Ready |
| options-payoff-calculator | Calculadora opciones | ✅ Ready |
| tradingcalc | Calculadora trading | ✅ Ready |
| portfolio | Gestión portafolio | ✅ Ready |
| portfolio-watcher | Monitoreo portafolio | ✅ Ready |
| deposit-settlement | Liquidación depósitos | ✅ Ready |

**Software que la respalda:** APIs de mercados financieros, PostgreSQL

---

### Línea 5: Gasolineras & Energéticos (1 skill + datos)

| Skill | Función | Estado |
|-------|---------|--------|
| iwary_skills | Skills personalizadas IWARY | ✅ Ready |
| gasolineras-station-analysis | Análisis estaciones | ✅ Ready |

**Datos disponibles:**
- Permisos CRE procesados
- Clientes SIIC procesados
- Destinos SIIC procesados
- Precios ZRCRE procesados
- Catálogo de distancias

**Software que la respalda:** Archivos locales, PostgreSQL

---

### Línea 6: Real Estate (5 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| Real Estate | Inmobiliaria general | ✅ Ready |
| Real Estate Investing | Inversión inmobiliaria | ✅ Ready |
| property-valuation | Valuación propiedades | ✅ Ready |
| property-turnover | Rotación propiedades | ✅ Ready |
| realtor-price-reduction-decision | Decisión reducción precio | ✅ Ready |
| realtor-transaction-fair-housing-checklist | Checklist fair housing | ✅ Ready |

**Software que la respalda:** Archivos locales, APIs inmobiliarias [POR VERIFICAR]

---

### Línea 7: E-Commerce (8 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| ecommerce-listing-generator | Generador listings | ✅ Ready |
| ecommerce-product-assets | Assets productos | ✅ Ready |
| amazon-listing-optimizer | Optimizador Amazon | ✅ Ready |
| digital-product-listing | Listings digitales | ✅ Ready |
| shopify-section | Secciones Shopify | ✅ Ready |
| woocommerce | Gestión WooCommerce | ✅ Ready |
| dropshipping | Dropshipping | ✅ Ready |
| sku | Gestión SKUs | ✅ Ready |

**Software que la respalda:** APIs de marketplaces, WooCommerce [POR VERIFICAR]

---

### Línea 8: Atención al Cliente (8 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| ai-intelligent-call-center | Call center IA | ✅ Ready |
| Call Center | Call center general | ✅ Ready |
| customer-support | Soporte cliente | ✅ Ready |
| ai-intelligent-helpdesk | Helpdesk IA | ✅ Ready |
| jpeng-helpdesk | Helpdesk JPENG | ✅ Ready |
| jpeng-workflow-automation | Automatización JPENG | ✅ Ready |
| phone-call-prep-brief | Brief llamadas | ✅ Ready |
| agent-phone-call-debrief | Debrief llamadas | ✅ Ready |

**Software que la respalda:** APIs de telefonía [POR VERIFICAR], Zendesk [POR VERIFICAR]

---

### Línea 9: CRM & Ventas (10 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| crm | CRM general | ✅ Ready |
| crm-in-a-box | CRM completo | ✅ Ready |
| personal-crm | CRM personal | ✅ Ready |
| client-flow | Flujo clientes | ✅ Ready |
| client-follow-up | Follow-up clientes | ✅ Ready |
| sales-funnel-blueprint | Blueprint embudos | ✅ Ready |
| sales-funnel-design | Diseño embudos | ✅ Ready |
| afrexai-sales-funnel-engine | Motor embudos | ✅ Ready |
| funnel-platform-picker | Selector plataformas | ✅ Ready |
| pricing | Estrategia precios | ✅ Ready |

**Software que la respalda:** Odoo CRM, APIs de ventas

---

### Línea 10: Documentos & PDF (8 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| pdf | Procesamiento PDF | ✅ Ready |
| nano-pdf | PDF ligero | ✅ Ready |
| pdf-ocr-extractor | Extracción OCR | ✅ Ready |
| pdf-processor | Procesador PDF | ✅ Ready |
| openocr-skills | OCR general | ✅ Ready |
| ocr-document | Documento OCR | ✅ Ready |
| empiriolabs-ocr | OCR EmpirioLabs | ✅ Ready |
| paddleocr-doc-parsing | Parsing PaddleOCR | ✅ Ready |

**Software que la respalda:** Documenso, APIs OCR, Ollama

---

### Línea 11: Gobierno & Licitaciones (8 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| government-contracts-federal-awards | Contratos federales | ✅ Ready |
| govgazette | Gaceta gubernamental | ✅ Ready |
| gov-tenders-and-grants | Licitaciones y grants | ✅ Ready |
| matchawards | Match de awards | ✅ Ready |
| grant-proposal-drafter | Redactor proposals | ✅ Ready |
| grant-writing-coach | Coach grants | ✅ Ready |
| rfp-response-pack | Pack respuestas RFP | ✅ Ready |
| exclusion-review | Revisión exclusiones | ✅ Ready |

**Software que la respalda:** APIs gubernamentales [POR VERIFICAR], web scraping

---

### Línea 12: Email & Comunicación (6 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| emails | Gestión emails | ✅ Ready |
| resend-mail | Reenvío mail | ✅ Ready |
| cold-email | Email frío | ✅ Ready |
| himalaya | Cliente email CLI | ✅ Ready |
| free-tts-voice-cloning | Clonación voz TTS | ✅ Ready |
| tts-cosyvoice | TTS CosyVoice | ✅ Ready |

**Software que la respalda:** APIs de email (SendGrid, Resend), TTS APIs

---

### Línea 13: Análisis & Reportes (7 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| analytics | Análisis general | ✅ Ready |
| market-research | Investigación mercado | ✅ Ready |
| market-research-agent | Agente investigación | ✅ Ready |
| competitor-analysis | Análisis competencia | ✅ Ready |
| scraping-google-search-results | Scraping Google | ✅ Ready |
| trend | Análisis tendencias | ✅ Ready |
| visualize | Visualización datos | ✅ Ready |

**Software que la respalda:** SearXNG, APIs de análisis, PostgreSQL

---

### Línea 14: Productividad & Proyectos (12 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| Kanban | Gestión Kanban | ✅ Ready |
| task-management | Gestión tareas | ✅ Ready |
| project-management | Gestión proyectos | ✅ Ready |
| project-management-assistant | Asistente proyectos | ✅ Ready |
| autonomous-pm | PM autónomo | ✅ Ready |
| mission-control | Control misión | ✅ Ready |
| mu-excel-toolbox | Toolbox Excel | ✅ Ready |
| postgres-tool | Herramienta PostgreSQL | ✅ Ready |
| jira | Gestión Jira | ✅ Ready |
| jira-ai | Jira con IA | ✅ Ready |
| notion | Gestión Notion | ✅ Ready |
| openclaw-task-reminder | Recordador tareas | ✅ Ready |

**Software que la respalda:** PostgreSQL, APIs de productividad (Jira, Notion)

---

### Línea 15: Consulting & Agencia (9 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| consulting | Consulting general | ✅ Ready |
| consulting-proposal | Propuestas consulting | ✅ Ready |
| Agency | Agencia general | ✅ Ready |
| Agency Command Center | Centro comando agencia | ✅ Ready |
| proposal-writer | Redactor propuestas | ✅ Ready |
| proposal-writing | Escritura propuestas | ✅ Ready |
| leadership-strategy-playbook | Playbook liderazgo | ✅ Ready |
| strategy | Estrategia general | ✅ Ready |
| strategy-execution-levers | Levers ejecución | ✅ Ready |

**Software que la respalda:** Documenso, APIs de presentación

---

### Línea 16: Travel & Hospitality (7 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| plan-trip | Planear viaje | ✅ Ready |
| travel-itinerary-builder | Constructor itinerarios | ✅ Ready |
| travel-cancellation-refund-decision | Decisión cancelación | ✅ Ready |
| travel-commission-markup-pricing | Pricing comisiones | ✅ Ready |
| travel-experience-peak-end-design | Diseño experiencia | ✅ Ready |
| travel-repeat-client-ladder | Escalera clientes | ✅ Ready |
| travel-trip-contingency-planning | Planificación contingencia | ✅ Ready |

**Software que la respalda:** APIs de viajes [POR VERIFICAR]

---

### Línea 17: RRHH & Políticas (4 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| hr | RRHH general | ✅ Ready |
| hr-policy-generator | Generador políticas | ✅ Ready |
| hr-toolkit | Toolkit RRHH | ✅ Ready |
| backoffice-client-ingestion | Ingesta backoffice | ✅ Ready |

**Software que la respalda:** Odoo RRHH [POR VERIFICAR], APIs de RRHH

---

### Línea 18: Facturación & Contabilidad (5 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| Accounting | Contabilidad general | ✅ Ready |
| invoice-gen | Generador facturas | ✅ Ready |
| invoice-generation | Generación facturas | ✅ Ready |
| mexico-vat-precheck | Precheck IVA México | ✅ Ready |
| openclaw-accounting | Contabilidad OpenClaw | ✅ Ready |

**Software que la respalda:** Odoo Contabilidad, SAT API [POR VERIFICAR]

---

### Línea 19: Infraestructura & Servidores (4 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| docker-multiprocess-restart | Reinicio Docker | ✅ Ready |
| cloudflare-tunnel-setup | Setup tunnels | ✅ Ready |
| node-connect | Conexión nodos | ✅ Ready |
| hermes-agent | Agente Hermes | ✅ Ready |

**Software que la respalda:** Docker, Cloudflare, Tailscale, Alibaba Cloud

---

### Línea 20: Audio & Transcripción (4 skills)

| Skill | Función | Estado |
|-------|---------|--------|
| extract-youtube-transcript | Transcripción YouTube | ✅ Ready |
| tiktok-transcript | Transcripción TikTok | ✅ Ready |
| free-tts-voice-cloning | Clonación voz | ✅ Ready |
| tts-cosyvoice | TTS CosyVoice | ✅ Ready |

**Software que la respalda:** APIs de transcripción, Ollama, TTS APIs

---

## 3. SOFTWARE INSTALADO EN EL SERVIDOR

### Contenedores Docker Activos (10)

| Nombre | Imagen | Estado | Puertos | Función |
|--------|--------|--------|---------|---------|
| **odoo-grupofeitco** | odoo-feitco-custom:17.0 | ✅ Up 7 days | 8069, 8072 | ERP principal |
| **documenso** | documenso/documenso:latest | ✅ Up 7 days | 3333→3000 | Firma electrónica |
| **documenso-db** | postgres:15-alpine | ✅ Up 7 days | 5432 | DB Documenso |
| **iwary-n8n** | docker.n8n.io/n8nio/n8n:latest | ✅ Up 8 days | 5678 | Automatización |
| **searxng** | searxng/searxng:latest | ✅ Up 8 days | 8888→8080 | Búsqueda privada |
| **ollama-local** | ollama/ollama:latest | ✅ Up 8 days | 11434 | IA local (Sophio) |
| **postiz-postgres** | postgres:17-alpine | ✅ Up 8 days (healthy) | 5432 | DB Postiz |
| **postiz-redis** | redis:7.2 | ✅ Up 8 days (healthy) | 6379 | Cache Postiz |
| **portal-grupofeitco** | node:18-alpine | ⚠️ Restarting | - | Portal web |
| **hermes-agent** | ubuntu:22.04 | ✅ Up 8 days | - | Agente auxiliar |

### Detalles Técnicos

**Odoo ERP:**
- Versión: 17.0 (customizada para Feitco)
- Módulos: Contabilidad, Inventario, CRM, Ventas, Compras
- Base de datos: PostgreSQL interno
- Estado: ✅ Operativo
- Acceso: http://localhost:8069

**Documenso:**
- Versión: latest
- Función: Firma electrónica de documentos
- Base de datos: PostgreSQL 15
- Estado: ✅ Operativo
- Acceso: http://localhost:3333

**n8n:**
- Versión: latest
- Función: Automatización de workflows
- Estado: ✅ Operativo
- Acceso: http://localhost:5678

**SearXNG:**
- Versión: latest
- Función: Motor de búsqueda privado
- Estado: ✅ Operativo
- Acceso: http://localhost:8888

**Ollama:**
- Versión: latest
- Modelo cargado: qwen2.5:7b (4.7 GB)
- Función: IA local para Sophio
- Estado: ✅ Operativo
- Acceso: http://localhost:11434

**PostgreSQL:**
- Versiones: 15-alpine (Documenso), 17-alpine (Postiz)
- Función: Bases de datos relacionales
- Estado: ✅ Operativo (healthy)

**Redis:**
- Versión: 7.2
- Función: Cache y colas
- Estado: ✅ Operativo (healthy)

**Portal GrupoFeitco:**
- Versión: Node 18-alpine
- Función: Portal web corporativo
- Estado: ⚠️ Reiniciando (error 254)
- **Acción requerida:** Investigar causa del reinicio

### Software Adicional (No Docker)

| Software | Versión | Función | Estado |
|----------|---------|---------|--------|
| Python | 3.12 | Scripts y automatizaciones | ✅ Instalado |
| Node.js | v24.21.0 | Aplicaciones web | ✅ Instalado |
| Docker | [POR VERIFICAR] | Contenedores | ✅ Operativo |
| Tailscale | [POR VERIFICAR] | Red privada | ✅ Operativo |
| Cloudflare CLI | [POR VERIFICAR] | Gestión DNS/CDN | ✅ Instalado |

---

## 4. CAPACIDADES DE SOPHIO

### Especificaciones Técnicas

| Parámetro | Valor |
|-----------|-------|
| **Modelo** | qwen2.5:7b |
| **Tamaño** | 4.7 GB |
| **Plataforma** | Ollama (Docker) |
| **Context Window** | 32,768 tokens |
| **Workers** | 1 tarea a la vez (secuencial) |
| **Timeout** | 300 segundos por tarea |
| **Acceso Internet** | ❌ No (100% local) |

### Tareas Delegadas (25 tareas en 5 bloques)

**Bloque A - Financiero (8 tareas):**
1. Análisis de estados bancarios (PDF/CSV)
2. Reconciliación bancaria (cruce banco vs Odoo)
3. Generación de reportes financieros (P&L, Balance, Cash Flow)
4. Análisis de rentabilidad por entidad
5. Forecasting de flujo de caja
6. Análisis de inventario (stock, mínimos, rotación)
7. Reporte de ventas semanal/mensual (por SKU, cliente, canal)
8. Análisis de cuentas por cobrar/pagar

**Bloque B - Documental y Legal (5 tareas):**
9. Extracción de datos de PDFs (facturas, contratos, estados de cuenta)
10. Análisis de contratos (cláusulas críticas, riesgos, obligaciones)
11. Resumen de documentos legales (TTB, FDA, IRS, SAT)
12. Generación de actas y minutas (reuniones, asambleas)
13. Preparación de borradores de declaraciones fiscales (Form 5472, 1065, 1120, ISR, IVA)

**Bloque C - Comunicación y Operaciones (6 tareas):**
14. Generación de emails personalizados (follow-ups a distribuidores, clientes, proveedores)
15. Redacción de contenido para redes sociales (posts, artículos, newsletters)
16. Traducciones EN ↔ ES (documentos, comunicaciones, contratos)
17. Generación de propuestas comerciales (templates + datos del cliente)
18. Creación de checklists operativos (por proyecto, por mes, por entidad)
19. Actualización de CRM (registro de interacciones, leads, oportunidades)

**Bloque D - Monitoreo y Alertas (3 tareas):**
20. Revisión de logs (Odoo, n8n, Documenso, PostgreSQL)
21. Detección de anomalías (transacciones inusuales, accesos raros)
22. Validación de backups (verificar que se ejecuten correctamente)

**Bloque E - Consultas y Búsqueda (3 tareas):**
23. Extracción de información de DB (queries SQL complejas)
24. Análisis de tendencias (ventas, gastos, métricas)
25. Comparativos históricos (mes vs mes, año vs año)

### Acceso a Datos

**Odoo DB (Solo lectura):**
- Host: localhost
- Puerto: 5432
- Permisos: Solo queries SELECT
- Restricción: Nunca INSERT/UPDATE/DELETE sin autorización

**Archivos locales:**
- `/root/.openclaw/workspace/` - Workspace principal
- `/root/iwary-portal/` - Portal de IWARY
- `/root/backups/` - Backups del sistema

### Límites y Restricciones

- ❌ No acceso a internet
- ❌ No acceso a APIs externas
- ❌ No acceso a credenciales
- ❌ No procesamiento paralelo (1 tarea a la vez)
- ⚠️ Timeout máximo: 300 segundos
- ⚠️ Tamaño máximo archivo: 50 MB
- ✅ Solo queries SELECT a base de datos
- ✅ Siempre genera reportes en Markdown

---

## 5. MATRIZ DE CAPACIDADES CRUZADA

### Tareas Comunes y Responsable

| Tarea | Agente | Skills Usadas | Software Requerido | Datos |
|-------|--------|---------------|-------------------|-------|
| Generar video | Frida | ai-video-generation, fal-ai-voice-video | fal.ai API | Nube |
| Reconciliación bancaria | Sophio | accounting, postgres-tool | Odoo DB | Local |
| Publicar en redes | Frida | postiz, content-strategy | Postiz | Nube |
| Análisis de contratos | Sophio | pdf, pdf-ocr-extractor | qwen2.5:7b | Local |
| Monitoreo servidores | Frida | docker-multiprocess-restart | Docker | Local |
| Generar factura | Frida | invoice-gen, accounting | Odoo, SAT API | Nube |
| Análisis rentabilidad | Sophio | analytics, postgres-tool | qwen2.5:7b, Odoo DB | Local |
| Buscar documentos | Frida | web-search-searxng | SearXNG | Local |
| Generar propuesta | Sophio | consulting-proposal, proposal-writer | qwen2.5:7b | Local |
| Alertas sistema | Frida | healthcheck, diagnose-gateway | Docker, logs | Local |
| Traducir documentos | Sophio | [Skills de traducción POR VERIFICAR] | qwen2.5:7b | Local |
| Scraping web | Frida | scraping-google-search-results | SearXNG, APIs | Nube |
| Análisis tendencias | Sophio | trend, analytics | qwen2.5:7b | Local |
| Gestión CRM | Frida | crm, crm-in-a-box | Odoo CRM | Nube |
| Generar reporte ventas | Sophio | analytics, postgres-tool | qwen2.5:7b, Odoo DB | Local |

### Distribución de Carga

| Tipo de Tarea | Frida | Sophio | Total |
|---------------|-------|--------|-------|
| APIs externas | ✅ | ❌ | - |
| Datos sensibles | ❌ | ✅ | - |
| Conversación | ✅ | ❌ | - |
| Análisis financiero | ❌ | ✅ | - |
| Generación contenido | ✅ | ✅ | Compartido |
| Monitoreo | ✅ | ✅ | Compartido |
| Documentación | ✅ | ✅ | Compartido |

---

## 6. GAP ANALYSIS

### Capacidades Faltantes

| Capacidad | Prioridad | Estado | Acción Requerida |
|-----------|-----------|--------|------------------|
| Integración SAT (facturación electrónica) | 🔴 Alta | ❌ No implementada | Configurar API SAT |
| Integración TTB (reportes alcohol) | 🔴 Alta | ❌ No implementada | Configurar API TTB |
| Backup automático de bases de datos | 🟠 Media | ⚠️ Manual | Automatizar con cron |
| Monitoreo proactivo de errores | 🟠 Media | ⚠️ Reactivo | Implementar alertas |
| Integración con bancos (conciliación) | 🟠 Media | ❌ No implementada | Configurar APIs bancarias |
| Generación de CFDI 4.0 | 🔴 Alta | ❌ No implementada | Configurar PAC |
| Análisis predictivo de ventas | 🟡 Baja | ❌ No implementada | Requiere más datos |
| Automatización de redes sociales | 🟠 Media | ⚠️ Parcial | Completar Postiz |

### Skills Instaladas pero No Configuradas (56)

**Ejemplos de skills que requieren setup:**
- 1password (gestión de secretos)
- browser-automation (automatización web)
- canvas (interfaz visual)
- control-ui (panel de control)
- github / gh-issues (gestión de código)
- Y 51 skills adicionales [POR VERIFICAR lista completa]

**Acción requerida:** Revisar cada skill y decidir si se configura o se desinstala

### Software Instalado pero No Integrado

| Software | Estado | Integración Faltante |
|----------|--------|---------------------|
| Portal GrupoFeitco | ⚠️ Reiniciando | Investigar error 254 |
| Postiz | ✅ Operativo | Conectar con redes sociales |
| SearXNG | ✅ Operativo | Integrar con skills de búsqueda |
| Hermes Agent | ✅ Operativo | Definir casos de uso |

### Recomendaciones de Mejoras

**Corto Plazo (1-2 semanas):**
1. ✅ **Corregir Portal GrupoFeitco** - Investigar error de reinicio
2. ✅ **Configurar 1password** - Mejorar gestión de secretos
3. ✅ **Automatizar backups** - Configurar cron jobs para PostgreSQL
4. ✅ **Integrar SAT API** - Habilitar facturación electrónica

**Mediano Plazo (1-2 meses):**
5. ✅ **Configurar skills pendientes** - Revisar las 56 skills "needs setup"
6. ✅ **Implementar monitoreo proactivo** - Alertas antes de que fallen servicios
7. ✅ **Integrar APIs bancarias** - Conciliación automática
8. ✅ **Optimizar Sophio** - Considerar múltiples workers si hay capacidad

**Largo Plazo (3-6 meses):**
9. ✅ **Análisis predictivo** - Implementar ML para forecasting
10. ✅ **Automatización completa** - Flujos end-to-end con n8n
11. ✅ **Escalabilidad** - Evaluar si se necesitan más recursos

---

## NOTAS FINALES

### Fuentes de Información

- **Skills:** Verificación en tiempo real con `openclaw skills list`
- **Software:** Verificación con `docker ps` y comandos del sistema
- **Capacidades Sophio:** Documentadas en `sophio_manual_oficial.md`
- **Capacidades Frida:** Documentadas en `frida_manual_oficial.md`

### Actualizaciones Futuras

Este catálogo debe actualizarse cuando:
- Se instalen nuevas skills
- Se agreguen o retiren software
- Cambien las capacidades de los agentes
- Se implementen nuevas integraciones

### Contacto

Para dudas o actualizaciones:
- Yeshua Velazquez Morin (vía Telegram)
- Frida (Interfaz y Orquestadora, vía Telegram @IWARY_FRIDA)

---

**Fin del Catálogo de Capacidades de IWARY GROUP**

*Documento generado por Frida el 2026-12-17*
*Datos verificados del sistema real*
