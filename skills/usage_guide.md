# Guía de Uso de Skills por Agente

**Última actualización:** 18 diciembre 2026

---

## 📋 Contexto Técnico

Las 200 skills están en un directorio compartido:
```
/root/.openclaw/workspace/skills/
```

Todas son accesibles por cualquier agente. La "asignación" es **conceptual**:
- **Skills locales:** Se ejecutan vía `local_llm_helper.sh` (ahorro de costos)
- **Skills de API:** Se ejecutan en Frida (nube) porque requieren APIs externas

---

## 🤖 Para Frida (Orquestadora)

### Cuando usar Skills LOCALES

Cuando recibas una tarea que use una skill de la lista **"Skills para Ejecución LOCAL"**:

1. **NO** la proceses tú con modelo de nube
2. Ejecuta: `bash /root/.openclaw/workspace/local_llm_helper.sh "PROMPT_USANDO_LA_SKILL"`
3. Captura la respuesta de Sophio (Ollama local)
4. Reporta el resultado

### Ejemplo de Uso Local

**Tarea:** "Extrae el texto de este PDF"  
**Skill:** pdf-extraction  
**Acción:**
```bash
bash /root/.openclaw/workspace/local_llm_helper.sh "Extrae el texto de /ruta/al/archivo.pdf"
```

### Lista de Skills para Ejecución LOCAL

Estas 155 skills deben ejecutarse localmente para ahorrar costos:

**Top 10 prioritarias (mayor ahorro):**
1. pdf-extraction — $15/mes
2. ocr-document — $10/mes
3. paddleocr-doc-parsing — $8/mes
4. laosi-pdf-processor — $7/mes
5. mu-excel-toolbox — $6/mes
6. scan-to-markdown — $5/mes
7. postgres-tool — $4/mes
8. portfolio — $3/mes
9. tradingcalc — $2/mes
10. options-payoff-calculator — $2/mes

**Ver lista completa en:** [README.md](./README.md)

---

## ☁️ Skills que Requieren APIs Externas

Estas 47 skills **DEBEN** ejecutarse en Frida (nube) porque necesitan APIs:

- fal.ai, Instagram, TikTok, Stripe, CoinGecko, etc.

**No hay alternativa local para estas.**

### Ejemplo de Uso en Nube

**Tarea:** "Genera un video con este texto"  
**Skill:** ai-video-generation  
**API requerida:** fal.ai  
**Acción:** Frida procesa directamente con su modelo de nube

### Lista de Skills de API

**Top 15:**
1. fal-ai-voice-video — fal.ai
2. ai-video-generation — fal.ai/Kling
3. instagram-marketing — Instagram API
4. instagram-reels-script — Instagram API
5. instagram-scraper — Instagram API
6. tiktok — TikTok API
7. tiktok-transcript — TikTok API
8. tiktok-trend-radar — TikTok API
9. stripe-payment — Stripe API
10. coingecko-api — CoinGecko
11. crypto-skill — CoinGecko
12. stock-market-dashboard — Polygon/Alpaca
13. video-generation — fal.ai
14. image-to-video — fal.ai
15. tensorslab-video — TensorsLab

**Ver lista completa en:** [README.md](./README.md)

---

## 💰 Optimización de Costos

### Regla General

| Tipo de Skill | Dónde Ejecutar | Costo |
|---------------|----------------|-------|
| Procesamiento local (PDF, OCR, DB) | Sophio vía `local_llm_helper.sh` | $0 |
| APIs externas (fal.ai, Instagram, etc.) | Frida (nube) | $$$ |

### Ahorro Potencial

Si Frida sigue esta guía para las 10 skills prioritarias:
- **Ahorro mensual:** $62
- **Ahorro anual:** $744

---

## 🔧 Comandos Útiles

### Verificar si local_llm_helper.sh está corriendo
```bash
ps aux | grep ollama
```

### Ejecutar skill localmente
```bash
bash /root/.openclaw/workspace/local_llm_helper.sh "Tu prompt aquí"
```

### Listar skills disponibles
```bash
openclaw skills list
```

### Ver skills que necesitan setup
```bash
openclaw skills list | grep "needs setup"
```

---

## 📚 Recursos Adicionales

- [README.md](./README.md) — Lista completa de skills
- [iwary_capabilities_catalog.md](../iwary_capabilities_catalog.md) — Catálogo detallado
- [sophio_manual_oficial.md](../sophio_manual_oficial.md) — Manual de Sophio

---

**IWARY HOLDING LLC © 2026**
